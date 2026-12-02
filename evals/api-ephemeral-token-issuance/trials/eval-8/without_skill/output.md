# Revocation design for Pellucid sandbox tokens

## Short answer

1. **Today:** stop keeping revocations for 24 hours. Keep each one only until the token's own `exp` plus clock skew. This is safe and cuts memory about 70x.
2. **Next:** stop broadcasting per-token revocations to every validator.
   - Use short-lived tokens that a host agent renews while the sandbox is alive. Teardown then means "stop renewing".
   - If Security needs a rejection time of a few seconds, use a sharded live-run check instead.
3. **Keep a small deny list** for rare hard kills (compromise or abuse). Do not use it for routine teardown.

## Why it OOMs

| Retention | Entries held (500k/s peak) | Raw size at ~20 B/entry | Realistic in a Go or Java map (2-3x) |
|---|---|---|---|
| 24 h (today) | 43.2 B | ~860 GB | ~2 TB |
| 20 min (full TTL) | 600 M | ~12 GB | ~30 GB |
| Until `exp` only (revoked at ~4 min, ~16 min left) | ~480 M | ~10 GB | ~25 GB |

- Every validator holds the full set, so each one pays this cost.
- The 24 h window is pointless. An expired token fails the `exp` check, so a revocation record older than the token's remaining life blocks nothing.
- If the 24 h figure is for audit, write revocations to an append-only log (Kafka or object storage). Do not keep them in validator memory.

## Step 1: hotfix (hours, low risk)

1. Confirm validators enforce `exp` with a leeway of at most 60 s. Check this first, because everything else depends on it.
2. Evict each record at `exp + leeway`, not at `revoked_at + 24h`.
3. Store records in a ring of per-minute buckets keyed by `exp`. Dropping a bucket is O(1) and avoids per-key GC churn.
4. Store a 128-bit hash of `jti`, not a 64-bit one. With ~480 M entries, a 64-bit hash gives roughly a 0.6% chance of at least one collision, which would wrongly reject a live token. 128 bits makes that negligible.
5. Don't publish a revocation when the token has less remaining life than your propagation delay.

This is still ~25 GB per validator, so treat it as a stopgap.

## Step 2: pick one target design

### Option A (recommended): short TTL plus renewal bound to liveness

- Mint 60-120 s tokens. A per-host agent renews them while the sandbox is alive.
- Teardown stops the renewal. Nothing is pushed to validators.
- Exposure after teardown is at most one TTL.
- Cost is about 1 M signs/s. Concurrency is 500k/s × 240 s ≈ 120 M runs (Little's law), and each renews every ~120 s. At roughly 40k Ed25519 signs/s/core, that is about 25 cores.
- Renewal runs host-to-signer in batches, so sandboxes see no extra round trip.
- Validators stay stateless, apart from a tiny hard-kill list.

### Option B: sharded live-run check (use if Security needs rejection in seconds)

- Store an allowlist of live `run_id`s, not a denylist of revoked tokens.
- The live set is bounded by concurrency, about 120 M × 16 B ≈ 2 GB in total. The denylist is about 480 M because tokens outlive runs by roughly 5x.
- Shard the live set by `hash(run_id)` across a KV store. Teardown deletes the key. Load is about 1 M writes/s across all shards.
- Route validators by `run_id` and cache positive results for 1-5 s. That cache TTL is your revocation latency.
- The cost is a hot-path lookup, so validators are no longer fully offline.

### Option C: keep 20 min TTL and the denylist, but fix the fan-out

- Put a `shard` claim in the token, or route by `run_id`. Each validator then holds only its shard.
- With 64 shards that is about 7.5 M entries, or roughly 150-400 MB per validator. This works, but it keeps the 500k/s write stream and the operational burden.

### Optional add-on: Bloom or cuckoo filters

- Use per-minute `exp` buckets that validators pull. At ~10-12 bits per entry, 480 M entries is about 600-720 MB, and it shrinks further when sharded.
- A filter hit falls through to the authoritative lookup, so a false positive never wrongly rejects a token.
- Staleness is the bucket interval plus pull time.
- This only helps if you stay with Option C.

## Step 3: hard-kill path (all options)

- Revoke by `run_id`, `tenant`, or `kid`. Expect a few events per day, so broadcast them to all validators.
- Rotate signing keys (`kid`) as the nuclear option.
- Optionally bind tokens to the sandbox with mTLS or DPoP. A token stolen after teardown is then useless without the sandbox's key. This reduces exposure but does not replace revocation, because a compromised sandbox can exfiltrate the key.

## Questions to settle with Security

Their request, "every teardown revokes its token", is a mechanism. The real requirement is likely "a torn-down sandbox's token stops working within X seconds".

| Required X | Design |
|---|---|
| ≥ 60 s | Option A. Simplest and cheapest. |
| ~1-5 s | Option B. |
| Instant | Cannot be offline. Needs a per-request check at the resource, with its availability cost. |

## Rollout order

1. Ship Step 1 and watch validator memory.
2. Get Security to agree an X, and ask what the 24 h was meant to protect against (probably nothing).
3. Prototype Option A, or B if X is a few seconds.
4. Dual-run: new tokens use the new scheme while old 20-minute tokens drain. This takes at most 20 minutes, so there is no big-bang cutover.
5. Remove the per-teardown broadcast and keep only the hard-kill list.

## Assumptions to check

- The 500k/s peak and 4 min median come from your message. Concurrency scales with mean run length, not median. A heavy tail makes the live set and the Option A signing load larger, so measure the mean.
- The byte sizes are estimates. Profile real per-entry overhead in your validator runtime before you size shards.