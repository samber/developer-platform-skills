# Two bugs, two fixes

## 1. Removed expiry check: security bug

**What's wrong.** DynamoDB TTL is background garbage collection. It is not an expiry guarantee. AWS says items are typically deleted within a few days of expiry, and the AWS docs have said "within 48 hours". Until deletion, expired items are still returned by `GetItem`, `Query` and `Scan`.

With the comparison gone, a token minted for 10 minutes stays valid for a day or two. Anyone who has a leaked or logged token keeps working access for that long. An agent whose run ended can also keep acting.

The cost angle is also bad. At 40k mints/s, 10-minute retention means about 24M live items. With deletion lag you carry many multiples of that, which means more storage, more stream and GSI churn, and bigger tables.

**Fix.**
1. **Restore the check, enforced in the authorizer.** After the `GetItem`, reject the token if `item.ttl <= now_epoch_seconds`. It is one integer compare in memory, so it costs microseconds. The latency is in the DynamoDB round trip, not the comparison.
2. **Keep `ttl` as a Number in epoch seconds.** DynamoDB TTL ignores other types. Allow 0 to a few seconds of skew, and fail closed if `ttl` is missing or malformed.
3. **Speed up the authorizer without dropping the check.**
   - Use API Gateway authorizer result caching with TTL ≤ about 30–60 s. This is acceptable only if you can tolerate that revocation delay.
   - Or add a per-Lambda in-memory cache that stores `min(item.ttl, now + 30 s)` as its expiry.
   - Or use DAX.
   - Or embed `exp` in the token (a signed prefix) so expired tokens are rejected before any DynamoDB call.
4. **Add a regression test.** Insert an item with `ttl = now - 1`. The authorizer must return 401. Then remove the comparison and confirm the test fails.
5. **Check for exposure.** For the period the change was live, look for tokens used after their `ttl`. Compare `now` with `ttl` in authorizer logs.

## 2. Melt at 02:10 and 02:20: synchronized thundering herd

**What's wrong.** Two things stack:
- **02:00 start.** About 2M jobs start at the same instant. At 40k mints/s, even a perfect system needs about 50 s to serve them. Anything over capacity gets throttled, retried and amplified.
- **The 10-minute TTL re-aligns the herd.** All tokens minted at about 02:00 expire at about 02:10. Every still-running job re-mints at that moment, and again at 02:20. Peaks at exact multiples of the TTL are the signature of this. Tokens expire in lockstep, so the herd never spreads out.

Retries without jitter, and on-demand DynamoDB or Lambda scaling limits, make each wave worse. Verify against metrics: DynamoDB `ThrottledRequests` and `WriteThrottleEvents`, Lambda `ConcurrentExecutions` and `Throttles`, and the mint endpoint's 429/5xx rate at 02:00, 02:10 and 02:20.

**Fix, in order of leverage.**
1. **Spread the starts.** Use EventBridge Scheduler flexible time windows, or a per-job deterministic offset such as `hash(job_id) mod 900 s`. Spreading 2M jobs over 15 minutes is about 2.2k mints/s, which is roughly 5% of capacity.
2. **Jitter renewal.**
   - Refresh proactively, at a random point in 50–80% of token lifetime. Do not wait for expiry.
   - Optionally issue `expires_in = 600 ± 20%` per token so waves cannot re-form.
3. **Retry safely.** Use exponential backoff with full jitter, a retry cap, and respect `Retry-After`.
4. **Protect the mint endpoint.**
   - Add admission control that returns 429 with `Retry-After` instead of melting.
   - Consider SQS or a token-bucket front for non-interactive mints.
   - Set Lambda reserved or provisioned concurrency for the 02:00 window.
   - Pre-warm the table. On-demand tables only absorb about 2x their previous peak quickly, so use the table's warm throughput setting or provisioned capacity with scheduled scaling around 02:00.
5. **Mint less.** Mint once per job, not per call. Refresh only for jobs that outlive their token. Consider a longer TTL for long-running jobs, which trades some security.

**Order of work.** Restore the expiry check today. Then add start-time jitter and renewal jitter. Those two changes remove most of the load.