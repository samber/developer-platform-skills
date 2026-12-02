# Token format, signing keys and capacity

## 1. Decision summary

The current design (one KMS `Sign` per mint, then a synchronous insert into one Aurora primary) cannot reach 1M mints/s. This section replaces it.

| Constraint | Current design | Why it fails |
|---|---|---|
| KMS `Sign` | 1 call per mint | Default asymmetric-sign quotas are in the hundreds per second per region. 1M/s is about 3,000x that. At list prices of roughly $0.03 to $0.15 per 10k requests, it costs about $3 to $15 per second ($260k to $1.3M per day). Both figures need checking against current pricing and quotas. Each call also adds 10 to 30 ms. |
| Aurora primary | 1 insert per mint | A single Postgres writer sustains tens of thousands of small inserts per second, not 1M. It is one region, so it is also a global SPOF and adds cross-ocean latency for most mints. |

**New design:**
1. Tokens are short-lived signed tokens (JWS, EdDSA), minted statelessly in memory.
2. KMS holds only a root key. It signs short-lived delegations to per-minter keys, at about 1 call per second fleet-wide.
3. The audit trail goes to a regional append-only log with group commit. Aurora keeps only low-rate control-plane state.
4. POPs verify locally with cached keys. They never call back to the mint region.

## 2. Token format

**Profile:** JWS compact serialization, `alg=EdDSA` (Ed25519). Verifiers pin the algorithm and ignore the header's `alg`, to block algorithm-confusion attacks. Anything else is rejected, including `none`, `HS*` and unknown `crit`.

**Header:** `{"alg":"EdDSA","typ":"hy+jwt","kid":"<minter key id>"}`

**Claims:**

| Claim | Meaning | Notes |
|---|---|---|
| `iss` | `https://auth.halyard.example` | Fixed string. |
| `aud` | Target service, for example `sandbox-gateway` | Verifiers reject any other audience. |
| `sub` | Agent or principal ID | Opaque ID, no PII. |
| `sbx` | Sandbox ID the token is bound to | Optional. Required for sandbox-scoped tokens. |
| `scp` | Scope set | Compact string or bitset, not free text. |
| `iat`, `exp` | Issue and expiry times | `exp - iat` ≤ 60 min. Default TTL 10 min. |
| `jti` | 128-bit random ID | Audit correlation, not a replay cache. |
| `gen` | Revocation epoch of the sandbox or principal | See §5. |

**Size target:** 300 bytes or less, which keeps it a cheap header on every request. Avoid embedding the delegation chain in the token.

**Properties and non-goals:**
- Tokens are bearer tokens. At launch, the 10-minute TTL and `aud`/`sbx` binding limit theft, but they do not stop replay inside the TTL.
- Sender-constrained tokens (DPoP or mTLS binding) are a post-launch option. The `cnf` claim is reserved for them.
- Tokens are not encrypted. Put no secrets in claims.

## 3. Key hierarchy

```
KMS root key (asymmetric, ES256 / P-256, multi-Region, never exported)
  └─ signs Delegation { kid, pubkey(Ed25519), region, not_before, not_after }
       └─ minter process key (Ed25519, generated in memory, never persisted)
            └─ signs each token
```

- **Root key.**
  - A KMS asymmetric key (ES256 / P-256, widely supported) is the trust anchor.
  - Its public key is pinned in POP configuration and shipped out of band.
  - A second root is provisioned and overlaps the first to allow rotation. Annual rotation is planned, and emergency rotation is a runbook item.
  - If KMS offers Ed25519 in our regions, we can switch the root to it. That is a convenience, not a requirement.
- **Delegations.**
  - Each minter process generates an Ed25519 keypair at startup and proves its identity to the key-issuer service (workload identity, with Nitro attestation as a later hardening step).
  - The key-issuer calls KMS `Sign` once per delegation.
  - Key lifetime is 6 hours. Delegation validity is the 6 hours plus a 10-minute lead.
  - Each minter pre-fetches its next delegation before the current one expires, so a KMS outage of up to about 6 hours does not stop minting.
  - KMS load is about (number of minters × 4 per day), which is far below any quota.
- **Verification rule.** A POP accepts a token if all of these hold:
  1. `kid` maps to a cached delegation that verifies under a pinned root.
  2. `iat` falls inside the delegation window.
  3. `exp - iat` ≤ max TTL.
  4. The signature verifies.
  5. `aud` matches, and `exp` is in the future with ±60 s skew.
  6. `gen` is not below the current revocation epoch.
- **Distribution to POPs.**
  - Delegations are pushed to all 40 POPs ahead of `not_before`, so the hot path never fetches.
  - A miss triggers a rate-limited pull from the key service, with a negative cache. Random `kid` values must not become a DoS vector.
- **Compromise handling.** If a minter key is compromised, publish its `kid` on a signed revocation feed pushed to POPs. Exposure is bounded by the propagation delay plus the token TTL. A root compromise means rotating the pinned anchor on all POPs, which is a manual, rehearsed runbook.

## 4. Audit path

Every issued token needs an audit record: `jti, sub, sbx, aud, scp, iat, exp, kid, region`, about 150 bytes.

- **Volume:** 1M/s × 150 B ≈ 150 MB/s, or about 13 TB per day raw. Plan for 3 to 5x compression in columnar storage.
- **Pipeline:**
  1. The minter appends to a regional durable log (MSK or Kinesis) in batches.
  2. **Group commit:** a token is released only after its batch is acknowledged by the log. This keeps the invariant "no token exists without a durable audit record" without a per-mint database round trip. It adds a few ms at p99, set by the batch window of a few ms.
  3. Consumers land the stream in object storage (Parquet) and an analytics store (for example ClickHouse) for queries.
- **Aurora keeps:** grants, sandbox-to-principal bindings, the key registry, and revocation state. These are low-rate writes. Aurora is not on the mint hot path.
- **If the log is unavailable,** minting fails closed in that region and traffic shifts to another region. We do not mint unaudited tokens.

## 5. Revocation

Short TTLs are the primary control. Explicit revocation covers sandbox teardown and abuse.

- Each sandbox and principal has a `gen` counter in the control plane. Bumping it invalidates all older tokens for that subject.
- The revocation feed is a small, signed, versioned list of (subject, minimum `gen`) plus revoked `kid`s. It is pushed to POPs, with a target propagation of 5 seconds or less at p99. The feed's size depends on churn, which we should measure.
- A POP that has not received a feed update within 60 seconds fails closed for tokens older than 60 seconds. This choice trades availability for safety. Product should confirm it.

## 6. Capacity model

These figures are planning estimates. A benchmark on the target instance type must confirm or replace them (see §8).

**Assumptions:**
- Ed25519 sign takes about 50 µs per core, and verify about 100 to 150 µs per core.
- The per-request cost of TLS and HTTP handling exceeds the signing cost.
- 1M mints/s is the global peak.

| Item | Estimate |
|---|---|
| Signing cost, 1M/s | about 50 core-seconds per second, so about 50 cores |
| Realistic per-instance throughput (8 vCPU incl. TLS/HTTP) | about 30k mints/s |
| Instances at 40% target utilization | about 85, so plan about 90 globally |
| Regions | at least 4, each sized to absorb one other region's loss (about 33% extra) |
| Audit log | about 150 MB/s ingest, about 13 TB/day raw |
| Root KMS calls | about 1/s fleet-wide, against a quota in the hundreds |
| POP verification | see below |

**POP verify load:** this depends on validations per mint, which is an open question (§7). If validations are 5x mints, global verify is 5M/s. That is about 125k/s per POP on average, or roughly 15 to 20 cores per POP before caching. Caching a verified `(token hash → result)` for the token's remaining life cuts most of that. Size POPs for peak, not average, and for bursts concentrated in a few POPs.

**Check the demand number.** 1M mints/s with a 10-minute TTL implies a very high mint-per-sandbox rate. For comparison, 10M concurrent sandboxes refreshing every 8 minutes need about 21k mints/s. If 1M/s comes from minting per request, the better fix is to mint per session and refresh. We should still provision for 1M/s at launch, but the demand model should be written down.

## 7. Open questions

1. What drives 1M mints/s (per request, per sandbox refresh, or a load-test target)? What is the validation-to-mint ratio?
2. Is "no token without a durable audit record" a hard requirement, or is a loss window of about 1 s acceptable? The answer decides group commit versus async logging.
3. Can the product accept fail-closed behavior at POPs when the revocation feed is stale (§5)?
4. Do any tokens need to be validated by third parties? If so, a JWKS-style public endpoint is needed.
5. Do compliance rules force the root key into a specific KMS key spec or a CloudHSM?

## 8. Acceptance gates before launch

- Load test the minter at 1.2M/s globally, with one region down, and record p50/p99/p999 mint latency. The group-commit window must be inside the latency budget.
- Prove the fail-closed path: kill the audit log in one region and confirm zero tokens are issued there.
- Run a key-rotation drill with zero rejected valid tokens, and an emergency revoke of a `kid` with measured propagation time to all 40 POPs.
- Run a negative test suite: wrong `alg`, `none`, expired, future `iat`, unknown `kid`, wrong `aud`, TTL over the max, and a stale `gen`. Each must be rejected.