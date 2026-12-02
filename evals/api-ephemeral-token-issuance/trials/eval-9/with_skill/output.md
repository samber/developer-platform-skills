# Ephemeral tokens for Fernhill: recommendation

**Verdict: you need none of the three.** Ship opaque random tokens stored hashed in your existing database, behind one gateway. That is the first rung in the skill's ranking: "efficiency under ~1k/s with one validator tier: opaque + store > signed > hybrid > capability".

| Idea you read about | Need it? | Why |
|---|---|---|
| Biscuit | No | It pays off only when token holders must narrow tokens offline, such as an agent handing a narrower token to a sub-agent without calling you. Your customers mint through your API. |
| Kafka revocation stream | No | It solves pushing revocations to many validators. You have one gateway, so revoking means deleting a row. |
| Per-region signing keys | No | Opaque tokens have no signatures. Even signed tokens would not need regional keys with one region. |

The sizing is small. 20 mints/s × a 2-hour worst-case TTL is about 144k live tokens, roughly 30 MB at ~200 B per row. That is one Postgres table.

## Assumptions

These answer the skill's clarifying questions. If one is wrong, the matching line in the revisit triggers below changes.

- You have Postgres, or something equivalent with conditional inserts.
- Callers are customer backends or CI jobs holding a long-lived key. Customers' sandboxes run on their side, not yours.
- No agent-to-sub-agent delegation, so one level: parent credential to token.
- A revoked token may keep working for a few seconds.
- Accounts have projects. Add an org level only if you already have one.
- Peak is 20 mints/s now and well under 1k/s in 18 months.

## 1. Invariant audit

You brought no plan, so these are the requirements your design must meet. The design below meets all seven.

1. **Never exceed the parent.** The mint endpoint runs an attenuation check on permissions and scopes.
2. **Check `exp` on every request.** Do not rely on row deletion, which is cleanup only.
3. **Every token is revocable.** Delete by `token_id`, `run_id`, `grant_id`, parent or tenant.
4. **Revocation state is bounded.** Token rows are simply deleted. The only tombstones are run-level ones, which drop after max TTL plus leeway.
5. **No mint permission on ephemeral tokens.** A token never carries `tokens:mint`.
6. **The parent key stays outside the run.** The CI job or agent receives only the child token.
7. **Empty scope means no access.** Omitted or empty grants return 400.

## 2. Mint contract

`POST /v1/tokens`, authenticated by a customer key that holds an explicit `tokens:mint` permission. Make that an opt-in grant or a new key type, never implicit.

**Request**
```json
{
  "run_id": "run_8812",
  "grant_id": "job_311",
  "ttl_seconds": 900,
  "grants": [
    { "permissions": ["read"],  "scopes": ["project:alpha"] },
    { "permissions": ["write"], "scopes": ["project:alpha/form:signup"] }
  ],
  "labels": { "purpose": "ci-deploy", "owner": "team-web" }
}
```
The request also carries an `Idempotency-Key` header. Skip `pop_jkt` (proof of possession). Customer CI cannot hide a private key from its own job code, so it adds cost without protection.

**Response:** the token (shown once), `token_id`, `run_id`, `expires_at`, and the effective grant echoed back.

**Errors:** reject, never silently narrow or clamp.

| Case | Status | Code |
|---|---|---|
| Parent invalid | 401 | `invalid_credential` |
| Parent lacks `tokens:mint` | 403 | `mint_not_permitted` |
| Grant wider than parent | 403 | `grant_exceeds_parent`, naming the pair |
| Unknown verb or resource, or empty scope | 400 | `invalid_grant` |
| TTL outside 15 min–2 h, or past the parent's remaining life | 400 | `ttl_exceeds_max`, stating the limit |
| Run or grant already revoked | 403 | `run_revoked` |
| Quota exceeded | 429 | `mint_quota_exceeded` with `Retry-After` |
| Idempotency key reused with a different body | 422 | `idempotency_key_mismatch` |

**Idempotency**
- Insert with a unique constraint on `(parent_id, idempotency_key)`.
- Keep the full response encrypted for a few minutes and return it on replay, then delete it. The alternative is returning 409 with the original `token_id`.
- Keep the window to minutes. Anyone holding the parent key and the idempotency key can re-obtain the secret inside it.

**Token format:** `fern_eph_` + 32 random bytes (base32 or base62) + a short checksum.
- The distinct prefix lets GitHub, GitLab and your own log scrubbers find leaked tokens.
- Follow your long-lived key conventions from `api-auth-key-management`.

**Quotas:** limit per parent credential and per tenant, separate from data-plane limits.
- Starting point, which you should tune: per-parent 5/s with burst 50 (fleets start in waves), per-tenant 10/s.
- Alert on repeated 429s from one parent. The parent is either mis-sized or compromised.

## 3. Grant model

- **Permissions** form a ladder: `read` < `write` < `own`. Own adds delete, share and permission changes. Add product verbs beside the ladder only if you have them.
- **Scopes** are resource paths: `tenant > project > resource`.
  - A grant on a node covers its children.
  - Match whole path segments, so `project:alpha` does not cover `project:alphabet`.
- **Attenuation rule:** every child entry, for each verb and scope, must be covered by some parent entry that implies the verb and holds the scope or an ancestor of it.
  - Write it as one pure function.
  - Property-test it with random parents and children.
- **`all` semantics:** pick one and document it. With 2-hour tokens, use **live**, meaning `all` includes projects created later. A parent with an explicit list can never mint `all`, and `all` never leaves the tenant.
- **Caps:** at most 10 grant entries and 50 IDs per entry, to bound row size. Skip scope-set references until a customer actually hits the cap.
- **Deny by default.** Unknown verbs and resource types are rejected.

## 4. Run lifecycle

1. The customer's trusted backend or CI orchestrator mints at job start with `run_id`. The long-lived key stays in the orchestrator's secret store.
2. Set TTL to p99 job duration plus about 20%, within 15 min–2 h. For longer jobs, use a median-based TTL and re-mint.
3. Re-mint from the orchestrator at about two thirds of TTL, with jitter. The job never holds anything that can mint.
4. Give each parallel job its own token. A fleet shares a `grant_id`, so one call can kill the whole job.
5. At teardown the customer calls `POST /v1/runs/{run_id}/revoke`. That deletes the run's rows and writes the tombstone.
6. Write docs for customers on injection, from safest to riskiest: a masked CI secret or file, then env var. Never put it in command-line arguments or an image layer.
7. Log `token_id`, `run_id`, `parent_id`, `tenant` and labels on every request.
8. **Optional later:** add workload-identity exchange (CI OIDC, such as GitHub Actions) so CI needs no stored long-lived key at all.
9. **Agent integrations:** treat each agent run like a CI job, with the same one-token-per-run rule.

## 5. Format rung and keys

**Rung:** opaque random token plus a central store. It was chosen by the line "under ~1k/s with one validator tier: opaque + store > signed > hybrid > capability".

**Storage schema (Postgres)**
```sql
tokens(
  token_hash bytea primary key,  -- SHA-256 of the token; never store the token
  token_id, parent_id, tenant_id, run_id, grant_id,
  grants jsonb, labels jsonb,
  iat timestamptz, exp timestamptz,
  idempotency_key, request_hash
)
-- indexes: (parent_id), (run_id), (grant_id), (tenant_id), (exp)
-- unique: (parent_id, idempotency_key)

run_tombstones(
  run_id primary key, not_before timestamptz, drop_after timestamptz
)
```

A plain SHA-256 is correct here, because the token is 256-bit random. A slow password hash would only waste CPU.

**Keys:** there are none to manage, which is the point. No KMS, no `kid`, no rotation runbook.

**Validation at the gateway**
1. Check the `fern_eph_` prefix and checksum.
2. Look up the row by hash.
3. Require `now < exp + leeway`, with 30 s leeway. At 30 s, your 15-minute minimum is well above the 10× rule.
4. Check the tenant and scope for the request.

Use a local cache of at most 5 s, or no cache at all. At a few hundred requests per second an indexed lookup is cheap.

## 6. Expiry and revocation

**Expiry**
- `exp` is checked on every request.
- Run an hourly batched `DELETE ... WHERE exp < now() - interval '1 hour'`. It is garbage collection only. At 100k–150k rows no partitioning is needed.
- If you ever reach hundreds of millions of rows, switch to time-bucketed partitions dropped whole.
- Create no per-token timers, jobs or queue messages.

**Revocation**
- Delete the row. Deleting by `token_id`, `run_id`, `grant_id`, `parent_id` or `tenant_id` covers every kill switch, and your single level of delegation means no ancestor chain is needed.
- Mint refuses any `run_id` or `grant_id` that has a tombstone, with `run_revoked`. Otherwise a killed run re-mints its way back.
- A tombstone holds `not_before = now + leeway` and `drop_after = latest exp + leeway`, or max TTL plus leeway when a re-mint may be in flight.
- Compromise response:
  1. Disable the parent key, so it cannot mint again.
  2. Delete `WHERE parent_id = …`.
  3. Query the mint log for what it minted.

**Published numbers** (put them in your security docs)
- Revocation latency: **≤ 5 s** with a 5 s gateway cache, or immediate with no cache.
- Live tokens: **~144k worst case** (20/s × 2 h).
- Revocation state: bounded by revocations per max-TTL window.

## 7. Gates and metrics

Ship only when each gate passes.

- **Attenuation:** a property test shows no child exceeds its parent, and mint returns 403 for every widening case.
- **Expiry:** an expired token is rejected while its row still exists.
- **Revocation:** a run revoke is rejected at the gateway within the published latency, and a re-mint for that run returns 403.
- **Bounded state:** table size and tombstone count stay flat over a load test longer than 2 hours.
- **Leak canary:** a fake token with the real prefix in env, logs and a crash dump is redacted or caught by the scanner.
- **Idempotency:** the same key and body return the same token. The same key with a different body returns 422.

**Metrics**
- Mints and denials per parent, and attenuation rejects.
- Live-token count.
- Gateway cache staleness.
- Expired-token rejects, which signal clock or re-mint bugs.
- Re-mint loop alert: tokens per run above `2 + 1.5 × (1 + elapsed / (2/3 × TTL))`. A flat tokens-per-hour threshold would fire on healthy long runs.
- Alert on a parent far above its baseline.

## Ship plan (about 4 weeks, 1–2 engineers)

| Week | Work |
|---|---|
| 1 | Grant model, the attenuation function with its property test, the schema, and mint with the error contract |
| 2 | Gateway validation, `exp` check, prefix and checksum, quotas, idempotency |
| 3 | Revoke endpoints for run, grant, token and parent, tombstones, the GC job, audit logging |
| 4 | Metrics, load test, canary test, docs (injection guidance, `all` semantics, the latency number), then a beta with 2–3 customers |

## When to revisit

Do not build ahead of these triggers.

- **Sustained mints above ~1k/s, a second region, or edge or third-party validators:** move to signed self-contained tokens (Ed25519, `kid`, generation revocation).
  - Per-region or per-shard signing keys wrapped by a KMS root belong at this step, not before.
  - Keep the `fern_eph_` prefix and claim shape so clients do not change.
- **Revocation must propagate to several validators within seconds:** add push (Redis pub/sub or Postgres `LISTEN/NOTIFY`) before reaching for Kafka. Add a streaming platform only if those fall short.
- **Agents must hand narrower tokens to sub-agents without calling you:** that is the only case for Biscuit. If it comes up, treat it as a new project.
- **You start hosting the sandboxes yourself:** add the host egress proxy so the token never enters the sandbox. Teardown then needs no record.