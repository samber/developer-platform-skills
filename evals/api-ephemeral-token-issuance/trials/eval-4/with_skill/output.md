# Token format, signing keys and capacity

**Status:** proposed replacement for the current mint path. Targets 1M mints/s globally at agents-product launch.

## 1. Why the current design does not meet 1M mints/s

I audited the current mint path against the invariants: a token cannot exceed its minter, `exp` is checked at validation, every token has a kill switch, revocation records are bounded, and the parent credential stays out of the sandbox. Two parts of the design fail on capacity. A third gap is a missing revocation design.

| # | Current design | Problem | Consequence at 1M/s |
|---|---|---|---|
| 1 | One KMS `Sign` call per mint | Managed-KMS signing has per-account, per-key request quotas. Published defaults are in the hundreds to low thousands per second per region, so verify yours. Even a raised quota is orders of magnitude short. | Mint fails with throttling at a small fraction of target. KMS also adds a network round trip and a per-call bill to every mint. |
| 2 | Synchronous write to one Aurora primary in us-east-1 | One writer, one region, and a durable write on the mint path. | Needs about 1M durable writes/s from a single writer, so mint is capped by Aurora. Every non-us-east-1 mint pays a cross-region round trip. A us-east-1 outage stops all minting worldwide. |
| 3 | No revocation mechanism in the doc | Invariant 3 requires a kill switch that covers every token. | A leaked run token stays valid until `exp`. |

Edge validation at about 40 POPs is the right topology. It only works with a signed, self-contained token, which this section specifies.

## 2. Decision: signed self-contained token with generation revocation

**Ranking line that chose the rung.** At 10k+/s with multi-region and edge validators: `signed > hybrid > opaque + store > capability`.

- **Opaque plus store** is out. It needs 1M durable writes/s plus about 900M live rows (see section 5), and every POP would need a store read per request.
- **Capability tokens (Biscuit or macaroons)** are not needed. They only pay off when a holder must narrow a token without calling us, and nothing in this design needs that. Revisit if agents spawn sub-agents offline.
- **Chosen: hybrid.** Signed token, plus an **asynchronous** mint log for audit. This keeps the audit record the current design wants and takes it off the hot path.

Mint performs no durable shared write and no KMS call. It scales by adding stateless mint nodes.

## 3. Token format

Public-key signed, compact, self-contained. The wire form is `<brand>_eph_<base64url(header)>.<base64url(claims)>.<base64url(sig)>`. The `<brand>_eph_` prefix is for secret scanning.

**Header:** `kid` and `typ`. The algorithm is pinned per `kid` server-side, and validators never read `alg` from the token.

**Claims.** The set is small because it travels on every request.

| Claim | Purpose |
|---|---|
| `jti` | `token_id`, for audit and single-token revocation |
| `sub` | minting credential |
| `anc` | every ancestor credential above `sub`, so revoking any of them kills this token at any delegation depth |
| `tid` | tenant, the coarsest kill switch and the quota key |
| `run` | run id, the run kill switch |
| `gid` | grant id, for job-level kill across sandboxes |
| `iat`, `nbf`, `exp` | generation and expiry |
| `g` | grants as `permissions x scopes`, capped in length |
| `roots` | every org or project node the grant touches, so a kill switch at any node catches the token |
| `aud` | which API family accepts it |
| `cnf.jkt` | optional proof-of-possession key thumbprint |

- **Large scope sets:** above a cap of a few tens of IDs, the token carries a `scope_set` ID and version and the validator resolves it. Never embed thousands of IDs.
- **Size:** a single-grant token is roughly 350-500 bytes on the wire. This is an estimate to confirm in the prototype.
- **Algorithm: Ed25519.** Signatures are small, fast and deterministic (RFC 8032), and verification needs only the public key, which is why POPs can verify without holding any signing secret.
- **Rejected:**
  - HMAC would put the minting secret on 40 POPs.
  - RSA is too slow to sign at this rate.
  - ECDSA is only for a customer-mandated case, with RFC 6979 nonces.
- **Idempotency without a write.** Derive `jti` as a keyed hash of `(parent_id, Idempotency-Key, canonical body hash)`. Floor `iat` to a 10 s bucket. A retry in the same bucket returns an identical token, and one crossing the bucket returns a second token with the same `jti`.
  - This path gives up the `422 idempotency_key_mismatch` check and quota deduplication. Count quota per mint call.
  - If a shard-local idempotency record is needed instead, keep it in the owning shard's memory for minutes. Never use a global store.

## 4. Signing keys

```
Root key (AWS KMS, asymmetric, never exported)
  └─ endorses ─►  Signing key per (region, mint shard)   Ed25519, generated in mint-node memory
                    └─ signs ─►  tokens
```

1. **Root key in KMS.** KMS is used only for key-lifecycle operations, at a rate of a few calls per key rotation, never per mint. These calls are:
   - **Endorsing** each new signing public key, or wrapping the private key for restart recovery.
   - **Signing the published key set** that validators trust.
2. **Short-lived signing keys per region and mint shard.** Each is generated on a schedule (proposed 24 h), held in mint-node memory, and wrapped by the root only if it must survive a restart.
3. **`kid` in every token.** Each `kid` encodes region and shard so incident response can target one shard.
4. **Key-set distribution to the 40 POPs.** A signed key set (public keys, validity windows, algorithm per `kid`) is pushed to POPs, with polling as a fallback. A POP rejects a token whose `kid` is not in its key set (`unknown_kid`).
5. **Rotation order.**
   1. Publish the new public key to all POPs and wait for propagation.
   2. Start signing with it.
   3. Stop signing with the old key.
   4. Keep the old public key verifiable for one max TTL.
   5. Remove it.

   Publishing the key before signing avoids tokens that edge POPs cannot yet verify.
6. **Compromise.** Remove the `kid` from the key set. Every token it signed dies with 401 `unknown_kid`. Orchestrators must re-mint on `unknown_kid` and must never re-mint on `token_revoked`. Blast radius is one region-shard key, not the whole fleet.
7. **KMS outage.** Minting continues on the keys already loaded. Only rotation and new-shard bootstrap pause, so the rotation cadence must tolerate several hours of KMS unavailability.

## 5. Capacity

Everything below is an order of magnitude. Benchmark it before you commit hardware.

**Inputs (assumptions to confirm).**
- Peak mints `R` = 1M/s.
- Mean TTL `T` = 15 min (900 s), with a max TTL cap of 30 min.
- A share of mints are re-mints of running jobs (at about 2/3 of TTL), which is part of `R` and not additional.
- Mint nodes spread over several regions.

**Live tokens.** `R × T` = 1,000,000 × 900 ≈ **900M live tokens**. At a 24 h TTL this would be about 86B, so the max-TTL cap is a capacity decision as well as a security one. With signed tokens this count costs nothing to store, because the store is the signature.

**Signing CPU.**
- Ed25519 signs in the tens of thousands per core per second.
- Parsing, the attenuation check and quota accounting often cost more than the signature. I assume about 10k mints/s per core end to end.
- 1M/s therefore needs about 100 cores at peak. Provision 2-3x headroom, and N+1 per region so one lost region does not drop below target. That is roughly 300 cores in total, a small fleet.
- Mint nodes are stateless, and capacity scales by adding nodes behind regional load balancers.

**Mint hot path checklist.**
- No KMS call per mint.
- No synchronous durable global write.
- Quota counters live in shard memory, keyed by parent credential then tenant.
- Idempotency is derived (no record) or held in shard-local memory.
- No per-token timer, job or queue message.

**Quotas.** Quota is keyed on the parent credential and then the tenant, so one customer's many parents cannot exhaust shared mint capacity. Burst is set above steady rate because run fleets start in waves. Denied mints are counted, and a parent hitting its quota repeatedly is either mis-sized or compromised.

**Audit log (replaces the Aurora write).**
- Each mint appends `{jti, sub, anc, tid, run, gid, iat, exp, grants, labels, kid}` to a regional, partitioned, append-only log. It carries no secret.
- At about 200 B per event, 1M/s is about 200 MB/s, or about 17 TB/day if sustained. Plan for the peak, not the average.
- The log drains to cheap columnar or object storage that is queryable by `tid`, `run`, `sub` and every ancestor in `anc`.
- It is asynchronous: if the log lags, minting continues. Size its buffer for a stated lag, for example 15 minutes.
- Aurora is not the system of record for mints. It can keep low-rate data (parent credentials, grant definitions, kill-switch records), which are orders of magnitude below 1M/s.
- Tradeoff to accept explicitly: after a mint node crash, a few seconds of mints may be missing from the log. If audit must be lossless, add a local durable buffer on the mint node and flush it. Do not put a synchronous global write back on the path.

**Validation at the edge.**
- A POP verifies a token's signature once, then caches "verified" by token hash until `exp`. Size verification CPU on new-token arrivals per POP, not on request rate.
- Every request still consults the in-memory revocation list.
- Worst case is `R × (number of POPs a token touches)`. Most runs hit one or two POPs, so the realistic figure is far below `R × 40`. Measure the actual fan-out in the prototype.
- No database read happens on any validation.

## 6. Expiry and revocation (needed for the capacity numbers to hold)

- **Expiry:** `exp` is checked on every request at every POP, with 30 s leeway. The shortest TTL is therefore at least 300 s. There are no timers, and there is nothing to delete.
- **Re-mint:** the orchestrator re-mints at about 2/3 of TTL with random jitter, so fleets started together do not re-mint together.
- **Revocation by generation:** a kill switch is a record `{key, not_before, drop_after}` for keys `run`, `gid`, `sub`, any entry in `anc`, `tid`, any node in `roots`, or `jti`. A POP rejects a token when any key it carries has a record with `not_before` later than the token's `iat`.
  - `not_before` is write time plus the leeway, so a mint node with a fast clock cannot stamp tokens past the cutoff.
  - `drop_after` is the latest known `exp` plus leeway, or `not_before` plus max TTL plus leeway. Lists therefore scale with revocations per window, not tokens issued.
- **Mint checks the same list.** A revoked credential cannot mint, and a revoked `run` or `gid` gets 403 `run_revoked`.
- **Propagation:** push over a stream to all 40 POPs, with polling as fallback. Proposed target: **p99 revocation latency of 5 s**, to be measured in staging and then published. Confirm 5 s is acceptable (see open questions). A POP whose feed is staler than the budget fails closed for the affected tenants or routes them to a central check.
- **Teardown must not write a record per run.** If every run teardown writes a record, `V` approaches `R`. At 1M/s with a 5 min mean remaining lifetime that is about 300M records in memory on every POP, which recreates the store problem. Mitigations in order:
  1. Keep the token out of the sandbox with a host egress proxy that injects `Authorization`. Dropping it from the proxy disables it with no record.
  2. Skip the record when the run's latest `exp` is closer than the revocation latency.
  3. Write a run record only when the token is readable by agent code and the run is aborted or suspect.

## 7. Gates before launch

| Gate | Pass condition |
|---|---|
| Mint load | 1M mints/s sustained for longer than the max TTL, p99 mint latency within target, zero KMS calls on the mint path (assert via KMS metrics). |
| Audit lag | Log lag stays under its budget at peak. Killing the log consumer does not slow minting. |
| Expiry | An expired token is rejected at a POP with no store lookup involved. |
| Revocation | A run kill switch rejects that run's tokens on all 40 POPs within the published latency, and re-mint for that run returns `run_revoked`. |
| Bounded state | Revocation-list size at a POP stays flat over a load test longer than max TTL. |
| Key rotation | Rotate a key under load with no `unknown_kid` for a valid token. Remove a key and confirm that only its tokens fail with `unknown_kid`. |
| Algorithm hygiene | Tokens with `alg: none`, an unknown `kid`, or an algorithm that differs from the one pinned for the `kid` are rejected. |
| Idempotency | The same key and body return the same token. A different body under the same key returns a different `jti`. |
| Attenuation | Property test: a child grant never exceeds its parent. Every widening case returns 403. |

**Metrics:** mint rate and denials per parent, attenuation rejects, live-token estimate, signing-key age and count per region, revocation propagation lag p99, POP feed staleness, `unknown_kid` and expired-token rejects (clock or re-mint bugs), clock drift above half the leeway, and audit-log lag. Alert on a re-mint loop when tokens per run exceed `2 + 1.5 × (1 + elapsed / (2/3 × TTL))`.

## 8. Open questions

These assumptions drive the numbers above. Please confirm or correct them.

1. **TTL and run length:** is 15 min mean and 30 min max right? What are the median, p99 and longest run, and what share of the 1M/s are re-mints?
2. **Revocation latency:** is 5 s acceptable? Under about 1 s would force a central check at the POPs and change the rung.
3. **Who mints:** your own orchestrator on the customer's behalf, customer backends, or agents minting for sub-agents? The last one promotes capability tokens.
4. **Audit requirement:** is a few seconds of lost audit events after a node crash acceptable, or must audit be lossless?
5. **Egress proxy:** will tokens be injected by a host proxy outside the sandbox? This decides whether teardown needs revocation records.
6. **Team and date:** who owns the revocation-feed service on call, and what is the ship date? A hard date with a thin team is the case where opaque tokens plus a store look tempting, but they do not reach 1M/s.