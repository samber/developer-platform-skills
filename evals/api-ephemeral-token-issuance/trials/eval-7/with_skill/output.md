# Ostrander ephemeral tokens: the expiry bug and the 02:10/02:20 melt

These are two separate bugs, and the second can hide the first. I haven't seen your code, so the second diagnosis is inferred from your timestamps. The first follows directly from how DynamoDB TTL works.

## 1. Invariant audit

| # | Invariant | Status |
|---|---|---|
| 2 | Validators check `exp` on every request, whatever the store does | **Violated.** The teammate removed the comparison. |
| 3 | Every token is revocable through a kill switch | Unknown. Confirm a run or parent kill switch exists. |
| 4 | Revocation records drop once no matching token is still accepted | Unknown, depends on #3. |
| 5-7 | No mint permission by default, parent credential outside the sandbox, empty scope means no access | Not shown in your description. Worth a quick check. |

## 2. What's wrong with removing the expiry comparison

"DynamoDB TTL deletes the item when it expires anyway" is wrong on timing. DynamoDB TTL is garbage collection, not expiry.

- AWS documents deletion as happening "typically within a few days after their expiration".
- Expired items still show up in `GetItem`, `Query` and `Scan` until they are physically deleted.
- Your 10-minute token is therefore valid for minutes to days after `ttl`, whenever the background sweep reaches that row.
- A leaked token from a prompt-injected agent run stays usable long after the run ended.
- The "10-minute ephemeral" security property no longer exists. It only holds on the lucky days when deletion is fast.

The performance argument doesn't hold either. By the time the authorizer has the item, `now < item.ttl + leeway` is one integer compare in memory and costs nothing. If the authorizer is slow, the cost is the DynamoDB read, not the comparison.

**Fix**
1. Restore the check after the read: reject when `now >= item.ttl + leeway`.
   - Use a leeway of about 30 s.
   - Keep the shortest TTL at least 10x the leeway. Your 10 minutes satisfies that.
   - Return a distinct error such as `token_expired`, so clients re-mint on it and you can count it.
2. Do not rely on filter expressions for `GetItem`, which doesn't support them. Compare in code.
3. Size storage for dead rows.
   - Live tokens are 40k/s × 600 s ≈ **24M**.
   - At a few days of lag, dead rows add roughly 3.5B per day, so about 10B rows (≈2 TB at ~200 B/row) after 3 days.
   - Cost and hot partitions follow from that.
4. Make revocation work.
   - TTL alone leaves a leaked token alive for its full lifetime.
   - Add `run_id`, `iat`, the parent chain and the tenant to each token.
   - Add kill-switch records `{key, not_before}` held in validator memory.
   - Set `not_before` to now plus the leeway.
   - Drop each record after the run's latest `exp` plus the leeway. Use the max TTL if a re-mint may be in flight.
   - Refuse to re-mint a revoked `run_id` with 403 `run_revoked`.
5. If the authorizer's latency is the real concern, change the format rather than the check.
   - At 40k mints/s the default rung is a signed self-contained token. Mint needs no durable shared write and validation is a cached signature check, so it has no DynamoDB read.
   - Revoke by generation.
   - If you stay opaque, store a hash of the token, never the token. Add a short in-memory cache, which adds the same number of seconds of revocation lag.
   - Optionally use time-bucketed tables dropped whole, instead of relying on row TTL.

## 3. The 02:00 → 02:10 → 02:20 melt

The 10-minute spacing matches your 10-minute TTL exactly. I infer this is synchronized expiry. If your orchestrator re-mints at expiry, or only after a 401, that matches the numbers.

- 02:00: 2M jobs start together and mint together. At about 40k/s that alone is roughly 50 s of saturated capacity.
- 02:10: all 2M tokens expire in the same second. Every job re-mints or retries at once, which is the same spike again.
- 02:20: the cycle repeats, because the jobs are still locked to the same phase.
- Retries without jitter on a melting endpoint widen each spike.

**Fix, in order of leverage**
1. **Re-mint early with jitter.** Re-mint from the orchestrator at about two thirds of TTL (≈6:40) plus random jitter, not at expiry or on a 401.
   - Accept both tokens until the old one expires.
   - Never re-mint from inside the sandbox.
2. **Stagger the starts.** Add jitter to the 02:00 scheduler, for example spread over 5-10 minutes if the jobs tolerate it.
   - This smooths the very first mint wave and keeps later waves out of phase.
   - Optionally add a few percent of random jitter to `exp` at mint.
3. **Mint quotas and a 429 contract.** Key the quota on the parent credential, then the tenant.
   - Set the burst above the steady rate, since fleets start in waves.
   - Return 429 with `Retry-After`.
   - Make clients back off exponentially with jitter, and make the mint idempotent via `Idempotency-Key` so retries don't double-mint.
4. **Remove synchronous durable work from the mint path.** If you keep opaque tokens, 40k durable writes/s is the bottleneck.
   - A signed token with a shard-local idempotency record and an async audit log removes it.
   - Don't use per-call KMS signing. Sign in memory with short-lived keys.
5. **Cap TTL by run length.** Set TTL to p99 run duration plus about 20% grace, and re-mint for the long tail. If most jobs end in under 10 minutes, many never need a second mint.

**Ship #1 with the expiry fix from section 2.** Jobs that run past 10 minutes have been working on zombie tokens. Once you enforce `exp`, they start failing at 02:10. Check this before the deploy:
- Compare run durations against the TTL.
- Confirm the orchestrator re-mints before expiry.
- Treat `token_expired` as a metric during the rollout.

## 4. Metrics and alerts

- Mint rate and denials per parent.
- Expired-token rejects. A spike signals a clock or re-mint bug.
- Mint rate one TTL after any large fleet start, so the 02:10 signature shows up early.
- Expiry-versus-GC lag, which is the gap between `ttl` and actual deletion.
- Tokens per run above `2 + 1.5 × (1 + elapsed / (2/3 × TTL))`. This catches re-mint loops without firing on healthy long runs.
- Revocation propagation lag p99.

## 5. Gates before you call it done

- **Expiry:** a test token whose `ttl` is in the past but whose row still exists is rejected.
- **Re-mint spread:** a load test starting 2M jobs shows the mint rate stays flat and below capacity at +6:40 and +10:00.
- **Revocation:** the run kill switch rejects that run's tokens on every validator within your published latency, and a re-mint for it is refused.
- **Bounded state:** revocation-list size stays flat over a test longer than the max TTL.

## 6. Questions that would change the answer

1. Is the 02:10 re-mint triggered at expiry, on a 401, or by retries?
2. Do any jobs run longer than 10 minutes?
3. How many seconds may a revoked token keep working?
4. Do validators run in one place or in several regions?
5. Is a hard ship date pushing you toward opaque tokens, or can you move to signed tokens?

Answers to 1-2 confirm or correct the diagnosis in section 3. Answers to 3-5 decide whether to stay opaque with a store or move to signed tokens.