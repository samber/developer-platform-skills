# Token revocation design for Tessellate

## 1. Problems with the plan

1. **Never removing entries is unnecessary.** A JWT is dead at `exp`, so a jti only needs to live until its token expires (at most 1 hour). Permanent entries grow without bound and slow every check.
2. **A Redis `SET` can't expire members.** `SADD` has no per-member TTL. Use one key per entry with `EXPIREAT`, or a sorted set scored by `exp` with periodic `ZREMRANGEBYSCORE`.
3. **A per-request Redis lookup from 3,000 pods is the wrong hot path.** It adds a network hop to every API call. It puts one key on the critical path across 6 regions, and a Redis outage becomes an API outage or a silent fail-open. The revocation set is tiny, so each pod should hold it in memory.
4. **jti-only revocation would not have helped last night.** At 2am nobody knew the jti. The agent may also mint a fresh token through `POST /tokens`. You need to revoke by run, and block re-minting.

## 2. Design

### 2.1 Token claims

Add these claims to the existing RS256 JWT:

| Claim | Purpose |
|---|---|
| `jti` | 128-bit random ID. Revokes one token. |
| `run` | Agent run ID. Revokes everything the run holds. |
| `ten` | Customer tenant ID. Used for tenant-wide kill. |
| `iat`, `exp` | Already present. `iat` is used for "not-before" rules. |

### 2.2 Three kinds of revocation entry

| Kind | Rule on the pod | Entry lifetime |
|---|---|---|
| `jti:<id>` | Deny if jti matches | Until that token's `exp`. If unknown, use now + max TTL + skew. |
| `run:<id>` | Deny if `run` matches | now + max TTL + skew |
| `tenant:<id>:nbf=T` | Deny if `ten` matches and `iat < T` | now + max TTL + skew |

- **Run revocation** is the primary 2am action: "kill this agent run."
- **Tenant-not-before** is the panic button. It denies every token issued before T for that customer, and the customer can re-mint afterwards.
- Gateway entries expire after max TTL + skew because every token they could match has expired by then.

### 2.3 Block re-minting (durable state)

Gateway entries expire, but the block on minting must not.

- Store run state in the durable DB: `runs.status = revoked`.
- `POST /tokens` refuses to mint or refresh for a revoked run.
- Do the same for tenant-level freezes.
- Without this, the agent just gets a new token.

### 2.4 Shorten the token TTL

- Drop `exp` from 1h to about 10 minutes, and add a refresh path that re-checks run and tenant state.
- The worst case without any revocation then falls from 60 minutes to about 10.
- Revocation is the fast path (seconds). The short TTL is the backstop if propagation breaks.
- Check the load first. 3,000 pods is not the issue. Mint volume is: tokens/run × 6 per hour.

### 2.5 Propagation

Source of truth is a revocation service in the home region. It writes a durable row (audit, who, why, when) and appends to an ordered, versioned log.

```
operator/customer → POST /revocations → DB row + version N appended
                                           │
                     replicated to each region's read store (Redis replica or stream)
                                           │
         pods pull GET /revocations?since=<version> every 1s  (304 when nothing changed)
                                           │
                     in-memory maps: jtis, runs, tenant_nbf
```

- **Pull with a version cursor** is the default.
  - It self-heals after a missed update, a pod restart or a partition.
  - Load is about 3,000 req/s on regional replicas. Nearly all are tiny 304s or empty deltas.
  - Add push (stream or pub/sub) later to cut latency below 1s. Pub/sub alone is lossy, so never rely on it.
- Pods poll **regional** read endpoints, never the home-region primary. This avoids cross-region fan-in from 3,000 clients.
- **Bootstrap:** a new pod loads a full snapshot (entries are bounded to about the last hour) before it passes its readiness probe.
- **Replication lag:** the log is monotonic, so a lagging region serves an older version. Pods only advance.

**SLO:** a revocation is enforced on 99% of pods within 5 seconds, and on all pods within 30 seconds.

### 2.6 Validator hot path

Local checks cost nanoseconds and make no network calls.

```go
func Validate(tok string) (*Claims, error) {
    c, err := verifyRS256AndExp(tok)        // sig, exp, aud, kid
    if err != nil { return nil, err }
    rv := revocations.Load()                // atomic pointer to immutable snapshot
    if rv.JTI[c.JTI] || rv.Run[c.Run] { return nil, ErrRevoked }
    if nbf, ok := rv.TenantNBF[c.Ten]; ok && c.IAT < nbf { return nil, ErrRevoked }
    if rv.Stale(maxStaleness) && c.IsDestructiveScope() { return nil, ErrRevocationStale }
    return c, nil
}
```

Apply deltas by building a new snapshot and swapping the pointer. This keeps the hot path lock-free.

### 2.7 Failure modes

- **Pod can't reach the revocation source for more than 60s:**
  - Fail **open** for read-only scopes, with an alert.
  - Fail **closed** for destructive or write scopes (`ErrRevocationStale`).
  - Fail-closed everywhere would turn a revocation-store outage into a full API outage. If you prefer that for some customers, make it a per-tenant flag.
- **Revocation service down:** existing enforcement continues from pod memory. Only new revocations stall, so run it multi-AZ with a runbook fallback (see §4).
- **Unknown jti:** accept it and store the entry with TTL now + max TTL.

### 2.8 Revoke API and access

- `POST /revocations` with body `{kind: jti|run|tenant, id, reason}`. It is idempotent, audited and rate-limited.
- Callers:
  - on-call ops, through a console button with a 2-click confirmation
  - customers through an API key with a `revoke` scope, scoped to their own tenant only
- Add a lookup: `GET /runs?tenant=…&active=true`, so on-call at 2am can see runs and pick one. Index issued tokens (`jti`, `run`, `ten`, `exp`) at mint time with a TTL.

### 2.9 Root-cause mitigations (outside revocation)

- Mint least-privilege tokens per run. Separate `files:delete` from `files:read` scopes and let customers choose.
- Add per-token rate limits and circuit breakers on destructive endpoints (for example, more than N deletes per minute trips an automatic run revocation).
- Optionally require step-up confirmation for bulk deletes.

## 3. Capacity

- Revocations are rare, probably under 1,000 per hour even at scale.
- Each entry is about 100 bytes, so memory is negligible.
- Polling 3,000 pods at 1/s is roughly 3k req/s of mostly empty responses. A regional replica handles it, and so does a small cache layer.

## 4. Rollout

1. **This week (stopgap):**
   - Ship the tenant `nbf` and run denylist as a config pushed to gateways.
   - Write a runbook for on-call.
2. **Weeks 1–2:**
   - Add the `run` and `ten` claims.
   - Build the revocation service, the DB table and the versioned log.
   - Add the mint-side checks.
3. **Weeks 2–3:**
   - Ship pod snapshot and delta polling.
   - Add the readiness gate and staleness logic.
   - Roll out region by region behind a flag.
4. **Week 4:**
   - Cut the TTL to 10 minutes.
   - Release the customer-facing revoke API.

## 5. Verification

- **Canary:** every minute, per region, mint a token, revoke it and assert 401 within 5s. Alert on failure. Run the same check with a positive control, so a broken probe can't pass silently.
- **Metrics:**
  - propagation lag (revoke time → version applied per pod)
  - per-pod staleness
  - deny counts by kind
  - snapshot size
- **Game day:** replay last night's scenario in staging with a mock injected agent. Target: customer calls, run killed everywhere within 30s, and re-mint refused.
- **Test the edge cases:**
  - revoke before the pod has seen the token
  - pod restart mid-incident
  - clock skew of ±60s on `iat` and `nbf`
  - partition between region and home
  - jti collision (should be impossible with 128-bit IDs)
  - mutation test: remove the `run` check and confirm that tests fail

## 6. Decisions for you

1. Max token TTL after the change (10 min suggested).
2. Fail-open or fail-closed on stale revocation data, per scope.
3. Whether customers can self-revoke, and whether tenant-wide freeze needs a second approver.