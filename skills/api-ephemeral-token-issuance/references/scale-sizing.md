# Scale sizing

Every figure here is an order of magnitude to benchmark on your own hardware and store, never a guarantee. Use it to see which rung breaks first, then measure.

## Inputs

- `R` - peak mints per second.
- `T` - mean token lifetime in seconds (not the max).
- `Q` - validations per second (API requests), usually far above `R`.
- `V` - revocations per second (run kill switches plus incident revocations).

Derived:

- Live tokens `L = R x T`.
- Revocation records live at once `= V x record lifetime` (record lifetime is at most the max TTL, and the remaining token lifetime when you know it).

## Live tokens at T = 15 minutes

| Mint rate | Live tokens | At ~200 bytes per stored row |
| --------- | ----------- | ---------------------------- |
| 10k/s     | ~9M         | ~2 GB                        |
| 100k/s    | ~90M        | ~18 GB                       |
| 1M/s      | ~900M       | ~180 GB, before replication  |

At T = 24 hours the same rates give ~0.9B, ~9B and ~86B live tokens. That is why bounding max TTL is a scale decision, not only a security one.

## Mint cost by rung

| Mint rate | Signed (Ed25519)                          | Opaque + store                                                                   |
| --------- | ----------------------------------------- | -------------------------------------------------------------------------------- |
| 10k/s     | well under one core of signing            | 10k writes/s: one replicated key-value cluster                                   |
| 100k/s    | a few cores                               | 100k writes/s: a sharded cluster, shard by tenant or parent                      |
| 1M/s      | tens of cores across stateless mint nodes | 1M writes/s plus ~900M live rows: many shards, replication doubles or triples it |

Assumptions to replace with your benchmark: Ed25519 signs in the tens of thousands per core per second and verifies somewhat slower; HMAC-SHA256 on a short claim set runs in the millions per core per second. Mint nodes add parsing, the attenuation check and quota accounting, which often cost more than the signature.

## Validation cost

- Signed tokens: one verification per new token per validator, then a cache hit until `exp`. Size validator CPU on `R x number of validator nodes a token touches`, not on `Q`.
- Opaque tokens: one store read per request minus cache hits. A seconds-long cache cuts reads by the request rate per token, and adds the same seconds of revocation lag.

## Revocation list size

- Incident and anomaly revocations only: `V` is small, the list stays tiny.
- Revoke on every run teardown: `V` approaches `R`. At 1M/s with a 5-minute mean remaining lifetime that is ~300M records on every validator, which re-creates the store problem in memory.
- Fixes, cheapest first:
  - Give each run record the run's latest `exp` plus leeway as its lifetime. Shrinks the list, does not remove it.
  - Skip the record when the run's latest `exp` is closer than the revocation latency.
  - Keep the token out of agent reach (host egress proxy, or a proof key agent code cannot read), so teardown needs no record. At 10k+ runs per second with a latency budget shorter than TTL, this is the only fix that keeps the list flat.

## Mint quotas

- Quota key: parent credential, then tenant. A tenant-wide cap stops one customer's thousand parents from exhausting shared mint capacity.
- Set a burst above the steady rate: run fleets start in waves.
- Count denied mints as a signal: a parent hitting its quota repeatedly is either mis-sized or compromised.

## Hot path checklist

- No synchronous durable global write on mint: the idempotency record is short-lived and shard-local (or derived, with no record), quota counters live in shard memory, the audit log is async.
- No per-token timer, job or queue message.
- No KMS call per mint.
- No database read per validation for signed tokens.
- Revocation list in validator memory, bounded by TTL.
