# Quillstack mint endpoint: contract and limits after the retry storm

## 1. Invariant audit and root cause

The incident has two failures that compound each other. I haven't seen your logs, so treat the arithmetic as a hypothesis.

- **No mint idempotency.** The SDK retried `POST /v1/tokens` on timeout. A timed-out mint usually still succeeded server-side, so each retry created another token. Most of the 1.8M were never used because the caller never saw the first response. Retries alone give at most 4× (1 call plus 3 retries), so 1.8M implies about 450k logical mints. That is still a runaway fan-out, or the SDK re-entering its own retry path.
- **No mint limit at any level.** The 1.8M works out to about 1,500 mints/s from one tenant for 20 minutes. Nothing capped the rate per parent credential, the rate per tenant, or the number of live tokens per tenant. The data-plane limits don't apply to minting.
- **Shared capacity with no per-tenant isolation.** One tenant used the whole pool, so other tenants got 503s. Nothing sheds the abusive tenant first.
- **Retry amplification during the outage.** Once the service degraded, 503s caused more SDK retries, which deepened the overload. I'm assuming this; check the retry logs.

Checks against the invariants:

- **Invariant 1 (attenuation) and Invariant 7 (empty scope = no access):** not implicated. Confirm they hold.
- **Invariant 5 (no mint permission on tokens by default):** not implicated, but check it. If run tokens could mint, the storm could also have come from inside sandboxes.
- **Steps 1 and 5 of the workflow:** violated. The mint endpoint lacks idempotency and a separate mint rate limit. Live-token count is unbounded.

## 2. Mint contract

### Request

```http
POST /v1/tokens
Authorization: Bearer <parent credential>
Idempotency-Key: <required>
```

The body is unchanged: `run_id`, optional `grant_id`, `ttl_seconds`, `grants`, `labels`.

### Idempotency (the direct fix)

1. **`Idempotency-Key` is required.** A missing key returns 400 `idempotency_key_required`. The SDK always supplies one, but a hand-rolled client can't skip it.
2. **The SDK generates the key once per logical mint and reuses it on every retry.** The key is derived from `run_id` plus a per-run mint sequence number, never a fresh random value per HTTP attempt. A fresh key per attempt is the most likely SDK bug, so check this first.
3. **Replay returns the same token.** A retry with the same key and body returns the original token. The window is minutes (suggest 10 min), because anyone holding the parent credential and the key can re-obtain the secret inside it.
4. **A reused key with a different body returns 422 `idempotency_key_mismatch`.**
5. **Replays are cheap.** Which mechanism fits depends on your rung (the skill gives three).
   - **Opaque tokens:** a conditional insert on `(parent_id, idempotency_key)`.
   - **Signed tokens with a record:** a shard-local short-lived record.
   - **Signed tokens without a record:** derive `token_id` from a keyed hash, with `iat` floored to 10 s.

   With the derived approach, count quota per call, not per distinct token.

### Run-level duplicate guard

Idempotency keys only help when the SDK reuses them. Add a second net keyed on `run_id`:

- The server tracks the live-token count per `run_id`.
- Healthy ceiling: `2 + 1.5 × (1 + elapsed / (2/3 × TTL))` tokens.
- Above the ceiling, mint returns 429 `run_mint_limit` and raises an alert. A run that needs 40 tokens is a bug, not a workload.

### New error codes

| Case | Status | Code |
| --- | --- | --- |
| Missing idempotency key | 400 | `idempotency_key_required` |
| Parent rate exceeded | 429 | `mint_quota_exceeded`, scope `parent`, with `Retry-After` |
| Tenant rate exceeded | 429 | `mint_quota_exceeded`, scope `tenant`, with `Retry-After` |
| Live-token cap exceeded | 429 | `live_token_cap_exceeded`, with `Retry-After` set to the oldest token's remaining life |
| Per-run ceiling | 429 | `run_mint_limit` |
| Service shedding load | 503 | `mint_overloaded`, with `Retry-After` |

Name the scope in every 429 so the caller can tell its own overuse from platform trouble. Wording follows `api-error-design`.

## 3. Limits

Limit mint separately from the data API, in this order of enforcement:

| Layer | Limit | Purpose |
| --- | --- | --- |
| Per parent credential | Token bucket: steady rate R_p, burst about 10 s of R_p | Stops one buggy orchestrator |
| Per tenant, all parents | Token bucket: steady rate R_t, burst about 10 s of R_t | One customer's thousand parents can't exhaust shared capacity |
| Per tenant, live tokens | Cap = R_t × max TTL × 0.5 | Bounds state and blast radius whatever the rate |
| Per `run_id` | Healthy-ceiling formula above | Catches re-mint loops |
| Global per mint node | Concurrency limit with load shedding | Protects the service itself |

**Numbers.** I don't have your legitimate peak, so these are placeholders to size from your own data:

- Set R_t to about 3× the p99 legitimate mint rate per tenant. Example: a nightly batch of 5,000 runs starting in 100 s is 50/s, so R_t is 150/s. The incident tenant ran at about 1,500/s, ten times that.
- Set R_p to about half of R_t.
- Cap live tokens per tenant at R_t × TTL × 0.5. With 150/s and a 15-minute TTL that is about 67k.
- Keep TTL at p99 run length plus a margin. Short TTLs make stray tokens self-clean, so the unused 1.8M would have expired on their own.
- Count denied mints, but don't charge them against the quota.

**Isolation under overload.**

- Shed per tenant first. When the service nears saturation, reject the tenant furthest above its fair share with 503 or 429 before any other tenant sees an error.
- Reserve a slice of capacity (for example 30%) that no single tenant can consume.
- Quota counters live in shard memory. Keep durable global writes off the hot path.

**Customer tiers.** Let enterprise customers raise R_t through a documented request path, not by removing the limit.

## 4. Client retry rules (SDK)

1. Retry only on timeout, connection error, 429 and 503. Never retry other 4xx.
2. Always reuse the same `Idempotency-Key` across attempts.
3. Honor `Retry-After`. Use exponential backoff with full jitter, a cap of 3 retries, and a per-process retry budget (for example retries ≤ 10% of mints) so a degraded service doesn't get 4× traffic.
4. Add a circuit breaker. After N consecutive failures, stop minting and wait, and let the orchestrator surface the failure instead of looping.
5. Treat `run_mint_limit` and `live_token_cap_exceeded` as non-retryable bugs to report. Retrying these makes the incident worse.
6. Log `token_id` and the idempotency key on every attempt, so a duplicate shows up as one `token_id`.

## 5. Format and signing keys

The incident doesn't force a change of rung, but the rung decides how cheap a replay is:

- **Over about 10k/s, or with several validator regions:** signed self-contained tokens with generation revocation. Mint then needs no durable shared write, so a replay costs CPU only.
- **Low rate, one gateway:** opaque plus store. Here each duplicate is a durable row, which is probably why you ran out of capacity. A conditional insert on `(parent_id, idempotency_key)` fixes it.

I need your rung to be more specific. If you are on an opaque store, mint capacity is bounded by store writes, so the live-token cap matters even more.

## 6. Expiry and revocation after the incident

- Unused tokens expire at `exp`. Check that validators enforce it and that your store's TTL deletion isn't the only mechanism.
- Cleanup: find the tenant's tokens by `parent_id` and `iat` window and write a kill switch `{parent, not_before}` if any are suspect. Otherwise let them expire.
- Add an automated response. When a parent hits its quota repeatedly, alert and optionally suspend its mint permission (a revocation-style record) until a human clears it.

## 7. Gates and metrics

**Gates, run in staging:**

1. **Idempotency.** Fire the same request 4 times with one key, including concurrently, and get one `token_id`. Reuse the key with a different body and get 422.
2. **Missing key.** A request without `Idempotency-Key` gets 400.
3. **Incident replay.** Drive one test tenant at 10× R_t with 3-retry clients. Check that:
   - the tenant is capped at its limits;
   - minted tokens stay below the live-token cap;
   - other tenants' mint p99 and error rate don't move.
4. **Retry budget.** Make the service return 503 for 60 s and check that client traffic stays within 1.1× baseline.
5. **Run ceiling.** Mint past the healthy ceiling for one `run_id` and get `run_mint_limit`.
6. **Bounded state.** Live-token count and idempotency records stay flat over a load test longer than max TTL.

**Metrics and alerts:**

- Mint rate, denials, and 429 count by scope, per parent and per tenant.
- Live tokens per tenant against its cap, alerting at 70%.
- Duplicate-replay rate. A spike means an SDK bug or a client with an unstable network.
- Tokens per run against the ceiling.
- Share of minted tokens never used (the ratio you noticed after the fact). Alert when it rises above a baseline.
- Per-tenant share of mint capacity. Alert above 40%.
- Mint node saturation, with shedding events.

## Questions to confirm before you set the numbers

1. What is your peak legitimate mint rate per tenant, today and in 18 months? What share are re-mints?
2. Which rung are you on (opaque store, signed, hybrid)? What exactly ran out of capacity: store writes, CPU or connections?
3. Did the SDK reuse an `Idempotency-Key`, or did it generate a new one per attempt? Did the endpoint already support idempotency?
4. What are your TTL and the longest run length?
5. How does the SDK treat 503 and 429 today (backoff, jitter, `Retry-After`)?
6. Who owns the mint service on call, and is a tier-based quota process acceptable to your sales team?