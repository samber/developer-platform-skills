# Ephemeral agent tokens: review of the Postgres plan, and the design to build

## Verdict

❌ Don't build the Postgres-row plan. It doesn't survive 200k mints/s, and it has a correctness bug at any scale.

✅ Build **stateless signed tokens**. Minting writes nothing. Auth verifies the signature and expiry in memory. A small cached revocation layer covers the cases where you need to kill tokens early.

**Next action:** get decisions on the five open questions at the bottom, then start phase 1.

---

## 1. What breaks in the current plan

Numbers use your inputs: 200k creates/s, TTL uniform 5–30 min (mean about 17.5 min). They are my estimates, so benchmark before quoting them.

| # | Problem | Detail |
|---|---------|--------|
| 1 | **Steady-state size** | 200k/s × ~1,050 s ≈ **210M live rows**, plus a B-tree on a random 32-byte hash. That is roughly 30–50 GB of heap and index with no locality, so cache hit rate is poor. |
| 2 | **Insert rate** | 200k single-row inserts/s with a random-key index means about 50 MB/s of WAL or more (full-page writes add to it), plus synchronous replica commits. One primary realistically sustains tens of thousands of such inserts/s, not 200k. It needs sharding before it ships. |
| 3 | **The DELETE cron** | Each run deletes about 12M rows (200k × 60 s) in one transaction. That means a WAL burst, minutes of runtime, and overlapping runs once it exceeds 60 s. Autovacuum can't keep pace, so heap and index bloat grow. Every token costs an insert, a delete, and a vacuum. |
| 4 | **Correctness bug** | "Middleware checks the row exists" means a token stays valid until the cron deletes it, at least 60 s late. If the cron stalls, expired tokens keep working indefinitely. Expiry has to be enforced at read time (`expires_at > now()`), never by cleanup. |
| 5 | **Read-after-write failure** | An orchestrator mints a token and uses it immediately. If auth reads from a replica, replication lag gives a spurious 401. If it reads from the primary, every API call hits your write bottleneck. |
| 6 | **Shared fate** | Postgres degraded means every agent job's auth fails, including requests that have nothing to do with token creation. |
| 7 | **Auth reads** | Every API call from every agent job does a DB lookup. Read volume is probably well above 200k/s and was not sized. |

What to keep from the plan:
- Short TTLs, a hard 5–30 min window.
- Account binding and scopes.
- The idea of never persisting the raw token.

Storing only `token_hash` was right. Stateless tokens remove the need to store anything.

---

## 2. Design

### 2.1 Token format

```
cvn_eph_v1.<kid>.<payload>.<mac>
```

- The `cvn_eph_` prefix makes tokens recognizable to secret scanners and in logs.
- `kid` is the signing-key id (see 2.4).
- `payload` is a compact binary encoding, base64url:

| Field | Size | Purpose |
|-------|------|---------|
| `ver` | 1 B | Format version. |
| `account_id` | 8–16 B | Tenant. |
| `parent_id` | 8–16 B | Long-lived credential that minted it. Needed for revocation. |
| `iat`, `exp` | 4 B each | Unix seconds. |
| `scopes` | varint ids | Granted scopes. Cap the count and keep total token size ≤ 512 B. |
| `jti` | 12 B random | Token id for audit and single-token revocation. |
| `job_id` | optional, ≤ 64 B | Customer's label, echoed in audit logs. |

- `mac` is **HMAC-SHA256** over `ver‖kid‖payload`.
- A token is about 100–150 bytes, roughly 140–200 characters encoded.

**HMAC or Ed25519?** Use HMAC if only your own services verify tokens. It runs in about 1 µs, versus tens of µs for Ed25519 verify. Switch to Ed25519 only if an untrusted party (customer-side, edge, partner) must verify without being able to mint. Decide this before phase 1, because it changes the key distribution model.

### 2.2 Mint endpoint

```
POST /v1/ephemeral-tokens
Authorization: Bearer <long-lived credential>
{ "scopes": ["pipelines:run"], "ttl_seconds": 900, "job_id": "..." }

201 { "token": "cvn_eph_v1...", "expires_at": "...", "token_id": "<jti>" }
Cache-Control: no-store
```

Rules enforced server-side:
1. **Scope attenuation.** Requested scopes must be a subset of the parent credential's scopes. Reject escalation with 403.
2. **TTL bounds.** Reject `ttl_seconds` outside 300–1800 with 400. Default 900 if omitted. Pivot cases to test: 299, 300, 1800, 1801, 0, negative, overflow.
3. **Rate limit** per parent credential and per account, with 429 and `Retry-After`. Without it, one runaway orchestrator can eat the 200k/s budget.
4. **Expiry** is `now()` on the issuer plus TTL, from one clock source. Don't trust client-supplied timestamps.
5. **Audit**, asynchronous: emit one event per mint (`account_id`, `parent_id`, `jti`, scope-set hash, `exp`) to a log pipeline such as Kafka or ClickHouse. Never write synchronously to Postgres per token. At 200k/s that is about 17B events a day, so decide the retention and sampling policy up front.

Mint cost is one random read, one HMAC, and encoding. A single core handles it well beyond 200k/s, so HTTP and TLS handling dominates. A handful of pods across 3 AZs is plenty. Size by load test.

### 2.3 Verification (auth middleware)

Every check below runs in-process, with no network call in the common case:

1. Parse the format, `ver`, and `kid`. Unknown `kid` means reject.
2. Verify the MAC in **constant time**.
3. Check `iat - leeway ≤ now < exp`, with leeway ≤ 30 s. Also reject if `exp - iat > MAX_TTL + leeway`. That caps the damage from a bug in a minter.
4. Check revocation (2.5).
5. Authorize the request against `scopes`.

```go
const (
    minTTL       = 5 * time.Minute  // product floor
    maxTTL       = 30 * time.Minute // product ceiling; also the key-overlap window
    clockLeeway  = 30 * time.Second // bounded NTP skew between mint and verify hosts
)

func (v *Verifier) Verify(raw string, now time.Time) (*Claims, error) {
    kid, payload, mac, err := parse(raw)
    if err != nil { return nil, ErrMalformed }
    key, ok := v.keys.Get(kid)
    if !ok { return nil, ErrUnknownKey }
    if !hmac.Equal(mac, sign(key, payload)) { return nil, ErrBadMAC }
    c, err := decode(payload)
    if err != nil { return nil, ErrMalformed }
    if now.Add(clockLeeway).Before(c.IssuedAt) || !now.Before(c.ExpiresAt) { return nil, ErrExpired }
    if c.ExpiresAt.Sub(c.IssuedAt) > maxTTL+clockLeeway { return nil, ErrTTLTooLong }
    if v.revoked(c) { return nil, ErrRevoked }
    return c, nil
}
```

### 2.4 Keys

- A KMS or HSM holds the root. Services receive derived signing keys, not the root.
- Rotate on a schedule, for example every 24 h, with a `kid` per key.
- Verifiers accept the **current and previous** keys. A retired key must stay valid for at least `maxTTL + clockLeeway` (about 31 min), so no live token is orphaned mid-life.
- Emergency rotation (suspected key leak) means dropping the old `kid` immediately. That invalidates every token it signed, which is acceptable because the longest lifetime is 30 min and orchestrators re-mint.
- Don't build per-account signing keys unless a customer requires cryptographic tenant isolation. If one does, derive the key as `HKDF(root, account_id)`.

### 2.5 Revocation

Stateless tokens can't be deleted, so revocation is a small, separate, cached layer:

| Need | Mechanism | Size |
|------|-----------|------|
| Revoke **all tokens of an account** (offboarding, incident) | Per-account `not_before` timestamp. Reject tokens with `iat < not_before`. | One row per affected account. |
| Revoke **a parent credential** (leaked API key) | Revoked-`parent_id` set. Reject tokens minted by it. | One row per revoked key. |
| Revoke **one token** (rare) | `jti` revocation set with TTL = the token's remaining lifetime. | At most revocation rate × 30 min. |

All three live in Postgres as the source of truth. Each verifier holds a copy in memory, refreshed by push (pub/sub) plus a poll every ≤ 10 s as backup.

**Propagation SLA:** revocation takes effect within about 10–60 s, well inside the 30 min token lifetime. If a verifier can't refresh, it keeps serving its last known state for up to 5 min, then raises an alert. Decide with security whether a verifier should then fail closed. My recommendation: fail open for ≤ 5 min and page, because failing closed turns a revocation-store outage into a full customer outage.

If a customer needs **immediate** per-token revocation or per-token usage metering, stateless tokens cannot give it. See section 4.

### 2.6 Scopes

- Define scopes as a registry of small integer ids, versioned. The token carries the ids.
- Resource-restricted grants (`pipeline_id=…`) are caveats appended to the payload. Verification must fail on an unknown caveat type.
- If the typical scope list exceeds the 512 B budget, store the full scope set content-addressed (`scope_sets(hash, scopes)`, tiny and cacheable) and put only the hash in the token.

### 2.7 Security checklist

- Tokens are bearer secrets. Never log them. Log `jti` only.
- Use constant-time MAC comparison.
- Reject any `alg`-style negotiation. Format and algorithm are fixed per `ver`.
- Never accept a token from a query string. Use the `Authorization` header only.
- Register the `cvn_eph_` prefix with secret-scanning partners (GitHub secret scanning). A leaked 15-min token is low risk, but it costs nothing.
- Treat the mint endpoint as the most sensitive new surface: separate rate limits, alerting on mint spikes per parent.

---

## 3. Tests to write first

Per the "break the code, check the test breaks" rule, mutation-test each guard.

- **Expiry boundary:** `now = exp - 1 s`, `exp`, `exp + 1 s`; `iat` in the future by `leeway - 1 s`, `leeway`, `leeway + 1 s`.
- **TTL bounds at mint:** 299, 300, 1800, 1801, 0, -1, `MaxInt64`.
- **Tamper:** flip one bit in each of `payload`, `mac`, `kid`. Truncate the token. Empty, oversized, non-base64 input.
- **Scope escalation:** a token requesting a scope its parent lacks; a parent whose scopes changed after the token was minted.
- **Key rotation:** a token signed by the previous key verifies up to `maxTTL + leeway` after rotation and fails after.
- **Revocation:** account `not_before`, parent revoke, single `jti`. Include a verifier with a stale cache, a failing refresh, and the 5 min stale cutoff.
- **Clock skew:** verifier clock ahead and behind by `leeway ± 1 s`.
- **Load:** mint at 250k/s sustained for 30 min on the real topology. Verify at 3× the expected auth rate. Record p99 latency and CPU per request.

---

## 4. Fallbacks if you need server-side state

Choose these only if a hard requirement rules out section 2:

| Option | Fits when | Cost |
|--------|-----------|------|
| **Redis/Valkey cluster**, `SET token_hash … EX ttl` | Opaque tokens required, or instant per-token revocation. | About 210M keys ≈ 30–40 GB RAM across several shards. Auth path depends on the cluster. Native TTL removes cleanup. |
| **DynamoDB-style KV with TTL** | Same needs, and you're on a cloud that offers it. | Per-write cost at 200k/s is significant. Expired items linger briefly, so still check `exp` on read. |
| **Postgres, time-partitioned** (hourly partitions, drop old ones, no DELETE) | Only if mint rate stays under about 20k/s. | Fixes bloat and cleanup. Does not fix the insert rate. |

Even in these options, always check `exp` on read and never rely on cleanup for correctness.

---

## 5. Rollout

1. **Phase 1, build and shadow:** minter, verifier library, key service, revocation tables. Test suite from section 3.
2. **Phase 2, internal canary:** your own orchestration jobs mint and verify. Check verify latency and the revocation SLA.
3. **Phase 3, opt-in customers:** feature flag per account, with dashboards on mint rate, 401 rate by reason, revocation propagation lag, key-rotation events.
4. **Phase 4, GA** with per-account quotas and alerts.

Run load tests at 2× the 12-month target (400k/s) before GA.

---

## Open questions to settle before phase 1

1. **Opaque or self-describing?** Will customers or partners inspect tokens, or must tokens reveal nothing?
2. **Who verifies?** Only your services (HMAC) or third parties (Ed25519)?
3. **Instant per-token revocation or per-token metering?** If yes, section 4 applies. If a 10–60 s window is acceptable, section 2 stands.
4. **Auth read rate.** What is the expected verifications per second? It doesn't change the design, but it sizes the verifier fleet and the revocation cache.
5. **Audit retention.** How long must per-mint events be kept, and is aggregated per-parent counting enough?