# Corvane ephemeral tokens: review of the Postgres plan, and the design to build

**Verdict: ❌ don't build the plan as written.** It breaks on two counts:

- **Scale.** 200k mints/s is not a job for a Postgres table plus a cron `DELETE`.
- **Safety.** The auth check skips three invariants, and none of them is a scale issue.

**Build instead:** signed, self-contained tokens (Ed25519) with generation-based revocation. A mint is a signature, with no durable write. Expiry is the `exp` check at the validator. There is no delete job.

## Assumptions I made

I couldn't ask questions first. Each answer below changes part of the design, so correct me on any that are wrong:

| # | Assumption | What it drives |
|---|---|---|
| 1 | Peak is 200k mints/s in 12 months. I don't know the share of re-mints or today's rate. | Format rung, revocation volume |
| 2 | Mean TTL is about 15 min, within your 5–30 min range. | Live-token count |
| 3 | Customer orchestrators mint with a long-lived key. Corvane doesn't host the sandboxes. | Teardown, injection path |
| 4 | Validators are one gateway tier, possibly several regions. | Revocation propagation |
| 5 | Revocation latency target is seconds (push), not sub-second. | Central check vs. push |
| 6 | Tenancy is account > project > resource (pipeline, dataset). | Scope hierarchy, kill-switch keys |

If you need sub-second revocation, or have a hard ship date with a thin team, the format choice in section 5 changes.

## 1. Invariant audit of the engineer's plan

| # | Invariant | Status | Why |
|---|---|---|---|
| 1 | A token must not exceed its minter | ⚠️ Unspecified | The plan has no attenuation check. As written, the mint endpoint is a privilege-escalation endpoint. |
| 2 | Validators check `exp` on every request | ❌ Violated | The middleware checks only that the row exists. The cron runs every 60 s, so a row outlives its `exp` by up to 60 s. Once the delete outruns its window, it outlives it by far longer. A 5-minute token can live 6 minutes or more. |
| 3 | Every token is revocable by run, parent chain or tenant | ❌ Violated | The table has no `run_id`, `grant_id`, parent or tenant column. You can delete one hash, but you can't kill a run, a job, or everything a compromised key minted. |
| 4 | Revocation records are bounded | n/a | There are no records. The unbounded state is the table itself. |
| 5 | Ephemeral tokens don't carry the mint permission | ⚠️ Unspecified | Scopes are a free column, so nothing prevents it. |
| 6 | The parent credential stays outside the sandbox | ⚠️ Unspecified | Nothing is said about where minting happens. |
| 7 | Empty scope means no access | ⚠️ Unspecified | The `scopes` column has no defined semantics. |

**Scale problems in the plan:**

- **Live rows.** Live tokens = rate × mean TTL = 200k × 900 s ≈ **180M** (60M at a 5-minute mean, 360M at 30 minutes). At about 200 B per row that is roughly 36 GB. The unique index on `token_hash` adds to that, and the index is the real cost.
- **Insert rate.** 200k indexed inserts per second, with random-hash keys that scatter writes across the whole index, is well beyond what a single well-tuned Postgres primary sustains (tens of thousands per second). Sharding fixes capacity but turns a "one table" plan into a distributed-store project.
- **The cron `DELETE`.** It removes about 12M rows per run, every minute, forever. That doubles the write load and the WAL. It leaves dead tuples that autovacuum can't clear, and it needs an index on `expires_at`, which makes every insert more expensive. Once a run takes longer than 60 s, runs overlap and the lag grows.
- **Hot path.** Every authenticated request becomes a database read, so the primary also carries your whole data-plane request rate.
- **Cost for no benefit.** Every mint is a durable global write, and the expiry machinery is work the validator would do for free with `exp`.
- **Missing contract parts.** There are no idempotency semantics, no quotas and no audit identity.

Figures here are orders of magnitude. Benchmark them on your own hardware before quoting them.

**What to keep:**

- **Postgres** stays the home for parent credentials, tenants, grant metadata and the (small) revocation-record source of truth.
- **Hash-before-store** applies to any token secret you store. Under this design you store none.

## 2. Mint contract

`POST /v1/tokens`, authenticated by a parent credential that holds an explicit `tokens:mint` permission. Existing keys get it as an opt-in grant or a new key type, never implicitly.

```http
POST /v1/tokens
Authorization: Bearer <parent credential>
Idempotency-Key: <caller-chosen>

{
  "run_id": "run_8812",
  "grant_id": "job_311",
  "ttl_seconds": 900,
  "grants": [
    { "permissions": ["read"],  "scopes": ["project:alpha", "project:beta"] },
    { "permissions": ["write"], "scopes": ["project:alpha/pipeline:events"] }
  ],
  "labels": { "agent": "eval-runner", "owner": "team-ml" }
}
```

The response carries `token` (shown once, prefix `corvane_eph_`), `token_id`, `run_id`, `expires_at`, and the **effective grant echoed back** so callers can diff it against what they asked for.

- **Bounds.** `ttl_seconds` is 300–1800 (5–30 min). Cap the `grants` length and the `labels` count and size.
- **Reject, never silently narrow or clamp.**

| Case | Status | Code |
|---|---|---|
| Invalid or expired parent | 401 | `invalid_credential` |
| Parent lacks `tokens:mint` | 403 | `mint_not_permitted` |
| Grant exceeds parent | 403 | `grant_exceeds_parent` (names the offending permission-scope pair) |
| Unknown verb or resource type, or empty scope | 400 | `invalid_grant` |
| TTL outside 300–1800 s, or beyond the parent's remaining life | 400 | `ttl_exceeds_max` (states the max) |
| Run or grant already killed | 403 | `run_revoked` |
| Quota exceeded | 429 | `mint_quota_exceeded` + `Retry-After` |
| Idempotency key reused with a different body | 422 | `idempotency_key_mismatch` (only on a rung that keeps a record, see below) |

- **Idempotency with no durable write.** The `token_id` is a keyed hash of `(parent_id, idempotency_key, canonical body hash)`, and `iat` is floored to a 10 s bucket. A retry in the same bucket yields an identical token. One that crosses a bucket yields a second token with the same `token_id`, so audit and revocation see one identity. This needs a deterministic signature (Ed25519), canonical serialization and a signed (non-encrypted) format.
  - **What you give up.** The `422` mismatch check goes away, and quota is counted per mint call.
  - **Exposure window.** Anyone holding the parent credential and the key can re-obtain the secret within the bucket.
  - **Alternative.** If you need the `422` check, keep a short-lived record (claims and body hash, no secret) on the shard that owns the parent.
- **Quotas.** Limit per parent credential, then per tenant, kept separate from data-plane limits. Counters live in shard memory. Set the burst above the steady rate, because job fleets start in waves. Count denied mints as a signal: a parent hitting its quota repeatedly is mis-sized or compromised. The 429 contract belongs in your rate-limit policy.
- **Caller authentication.** Rank the options by what a leak costs: workload-identity exchange (CI OIDC or cloud identity, no stored secret) > short-lived parent token > long-lived API key. Offer all three, and document that the long-lived key stays in the orchestrator's secret store, never in a sandbox or image.
- **Companion endpoints:**
  - `POST /v1/runs/{run_id}/revoke`: writes the run kill switch, idempotent, returns the `not_before` it wrote.
  - `POST /v1/grants/{grant_id}/revoke`: job-level kill switch across sandboxes.
  - `POST /v1/tokens/{token_id}/revoke`: writes a `token_id` record.
  - `POST /v1/tokens/introspect`: RFC 7662 shape, for third parties that can't validate locally. It is a central check by design, so rate-limit it.

## 3. Grant model

- **Two axes.** *Permission* is ordered `read` < `write` < `own` (own adds delete, share and permission changes). *Scope* is the resource hierarchy `tenant > project > resource`, where a grant on a node covers its children.
- **Grants are a short list of `permissions × scopes` entries.** Never one flat string per pair (`project_a_write`), which multiplies verbs by resources and hits token-size limits at 2,000 projects.
- **Attenuation rule.** Every child entry must be covered by some parent entry on both axes. Write it as a pure function and property-test it.
- **`all` semantics (my default, flag it if you disagree).** `all` means *live*: it covers resources created later, and it never leaves the parent's tenant. A parent holding an explicit list can't mint `all`. I chose live because a snapshot would force the mint path to enumerate resources at 200k/s. Write this sentence in the API reference either way.
- **Large scope sets.** Embed up to a cap of about 20 IDs. Above that, reference a server-side scope set by ID and version. Never put 10,000 IDs in a token.
- **Deny by default.** Empty scope, unknown resource type or unknown verb means no access.
- **No mint permission on ephemeral tokens** unless nested delegation is an explicit product requirement. If it is, cap depth at 2, require each level to narrow, and carry the whole ancestor chain in the claims.

## 4. Run lifecycle

1. The **customer's orchestrator**, outside the sandbox, mints at job start with `run_id` bound in the claims. The parent key never enters the sandbox.
2. **TTL** is the p99 run duration plus a margin, within 5–30 min. For long tails, set TTL near the median and re-mint. Never use "24 hours to be safe".
3. **Re-mint** from the orchestrator at about ⅔ of TTL with random jitter, so jobs started together don't re-mint in the same second. The sandbox holds no refresh capability.
4. **Injection.** Ship a reference **egress proxy or sidecar** that adds the `Authorization` header outside the sandbox. If the customer can't use it, the fallback is a local metadata endpoint or a mounted file. Never an environment variable, a command-line argument or an image layer.
5. **Per-run budget** (requests, writes, spend) keyed on `run_id`.
6. **Log** `token_id`, `run_id`, parent chain and labels on every request.
7. **Teardown** depends on who can read the token:
   - **Proxy-held.** Dropping the token from the proxy disables it. No record is needed.
   - **Readable by agent code.** The agent may have copied it, so the orchestrator calls `POST /v1/runs/{id}/revoke`.
   - **Skip the record** only when the run's last `exp` is closer than the revocation latency.

Parallel sandboxes get one token each, never a shared one. A job spanning many sandboxes shares a `grant_id`.

## 5. Format rung and key hierarchy

**Ranking line used:** efficiency at 10k+/s: `signed > hybrid > opaque + store > capability`. Signed wins at your rate and with several validator regions. Your engineer's design is the opaque rung, which ranks third at this rate.

**Choice: signed self-contained token with generation revocation, and an async mint log.** Adding the log makes it the hybrid rung. The log is off the hot path, so if it lags, minting continues. The unknown is whether customers need an audit record of every mint. If they do, stream mints (claims, no secret) to Kafka and then ClickHouse. Never write them to the primary Postgres.

- **Claims:** `kid` (header), `jti`, `sub` (parent), `anc` (every ancestor credential), `tid` (tenant), `run`, `gid`, `iat`, `exp`, `g` (grants), `aud`, plus every project node the grants touch. These are the keys a kill switch can match on.
- **Algorithm:** Ed25519. It is deterministic, which idempotency needs, and validators hold only the public key.
- **Cost:** about 200k signs/s, roughly a few cores of pure signing, but mint nodes also do parsing, attenuation and quota accounting, which often cost more. Plan tens of stateless mint nodes. **Benchmark before committing.**
- **Key hierarchy:**
  1. Root key in a KMS or HSM, never exported.
  2. Short-lived signing keys per region or mint shard, wrapped by the root and loaded into mint-node memory. **No KMS call per mint**, because managed-KMS request quotas sit far below this rate.
  3. Publish the new public key to validators before signing with it. Keep a retired key verifiable for one max TTL (30 min plus leeway), then remove it.
- **Validation order:** `aud` and prefix, then signature (pinned algorithm per `kid`, never read from the token, reject `alg: none`), then `exp` and `nbf` with leeway, then the revocation list. Cache "signature verified" by token hash until `exp`, but check the revocation list on every request.
- **Sender constraint (DPoP-style).** Optional. It helps only when agent code can't read the private key and validators reject pre-signed proofs. A software key inside the sandbox leaks together with the token.

## 6. Expiry and revocation

**Expiry**

- **`exp` is the only authority.** There is no cleanup job and no timer, job or queue message per token.
- **Live tokens** ≈ 200k × 900 s ≈ **180M**, but with signed tokens nothing holds them. They exist only in clients.
- **Clock leeway** is 30 s, and the shortest TTL (5 min) is exactly 10× that, which is the minimum margin. Alert on clock drift above 15 s on mint nodes and validators.
- **Burst expiry.** Jittered re-mint at ⅔ of TTL spreads it. Watch the mint rate one TTL after any large fleet start.
- **Derived state** (sessions, leases, temp resources) carries `run_id` and its own `exp`, never longer than the token that created it, and is reclaimed by a sweeper that only frees space.

**Revocation by generation, not by token**

A kill switch is a record `{key, not_before, drop_after}`: reject tokens under this key issued before `not_before`.

| Key | Kills | `not_before` | `drop_after` |
|---|---|---|---|
| `run:<id>` | One run | now + 30 s | run's latest `exp` + 30 s (max TTL if a re-mint may be in flight) |
| `grant:<id>` | One job across sandboxes | now + 30 s | same rule |
| `parent:<id>` | Everything a compromised credential minted, at any delegation depth | now + 30 s | `not_before` + 30 min + 30 s |
| `tenant:<id>` | A whole tenant | now + 30 s | same as `parent` |

- **The 30 s margin on `not_before`** stops a mint node with a fast clock from stamping tokens past the cutoff.
- **Mint checks the same list.**
  - A revoked credential can't mint.
  - While a run or grant record is live, mint refuses that `run_id` with 403 `run_revoked`. Without this a killed run re-mints its way back.
  - Under a tenant record, the mint node stamps `iat` no earlier than `not_before`, so new tokens aren't dead on arrival.
- **401 cause names.** `token_revoked` versus `unknown_kid` (after key rotation). Orchestrators re-mint only on `unknown_kid`.
- **Propagation.** Push the records to validators over pub/sub or a streamed snapshot, with pull as a fallback. Latency equals propagation lag.
- **Published latency number.** I propose **revocation effective within 5 s p99**. Measure it end to end in staging before publishing. If a validator's feed goes staler than the budget, fail closed for the affected tenants or switch them to a central check.

**The scale trap: revoking on every teardown.** If every run revokes at teardown, revocations per second approach the mint rate.

- **Rough size.** Records at once ≈ 200k/s × mean remaining token life. At about 5 minutes remaining, that is ~60M records in memory on every validator. That re-creates the store problem you were escaping.
- **The fix, cheapest first:**
  1. Give each record a lifetime of the run's latest `exp` plus leeway.
  2. Skip the record when `exp` is closer than the latency budget.
  3. Keep the token out of agent reach with the egress proxy, so teardown needs no record. At your rate, **this is the only fix that keeps the list flat.**
- **Outcome.** The proxy is the default, and run revocation stays an incident tool, not a per-job step. Document that tokens readable by agent code carry up to 30 min of exposure unless the customer revokes, and size validators for the share who do.

**Incident levers**

1. Write a `parent` record.
2. Disable the parent credential so it can't mint again.
3. Query the mint log by ancestor chain.
4. If a signing key leaked, remove it from the validator key set. Everything it signed fails with `unknown_kid`, and orchestrators re-mint.

**Failure modes**

- **Mint path down.** Already-minted tokens work until `exp`. New runs wait or fail to start, and never fall back to the parent key.
- **Revocation path down.** The two incident levers are removing a signing key and disabling the parent credential.

## 7. Gates and metrics

Iterate until every gate passes.

| Gate | Pass condition |
|---|---|
| Attenuation | A property test shows no child grant exceeds its parent across random grants. Mint returns 403 for every widening case. |
| Expiry | An expired token is rejected while still inside the leeway-adjusted window. A test with a long-lived cache entry past `exp` fails closed. |
| Revocation | A run kill switch rejects that run's tokens on every validator within the published latency, measured in staging. A re-mint for that run is refused. |
| Bounded state | The revocation-list size stays flat over a load test longer than the max TTL. |
| Leak paths | A canary token in sandbox env, logs and crash dumps is caught by the `corvane_eph_` secret-scanning prefix. With the proxy, the token is absent from the sandbox filesystem, environment and a memory dump. |
| Idempotency | The same key and body return the same token. A different body under the same key gets a distinct `token_id`, or a 422 if you keep a record. |

**Metrics:**

- Mint rate and denials per parent, and attenuation rejects.
- Live-token estimate (rate × mean TTL).
- Revocation propagation lag p99 and validator feed staleness.
- Expired-token rejects, which point to clock or re-mint bugs.
- Mint-node clock drift.
- **Re-mint loop alert:** tokens per run above `2 + 1.5 × (1 + elapsed / (⅔ × TTL))`. A fixed per-hour threshold fires on every healthy long run.
- Alert on any parent minting far above its baseline.

## What I need from you

1. **Peak mint rate today** and the share that are re-mints. This decides whether the rung change is urgent now or can follow the first year.
2. **Revocation latency tolerance.** If it is under about 1 s, signed tokens won't meet it, and you'd need a central check.
3. **Do customers need an audit record of every mint?** That decides whether the async log is in scope for the first release.
4. **Who owns the revocation feed on call?** It is a new service, and someone has to carry its pager.
5. **Do you host any sandboxes?** If you do, the proxy becomes the default path and teardown records mostly disappear.