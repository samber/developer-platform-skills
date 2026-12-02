Next action: ship a per-tenant mint limiter with a kill switch (about 1 day), then idempotency keys (about 1 week). Contract and limits below.

## Root causes

1. Mint is not idempotent. A timeout after a successful mint makes the retry create a second token.
2. No per-tenant limit on mint. One tenant can consume all capacity.
3. No cap on outstanding tokens, so unused tokens pile up.
4. The 503s had no `Retry-After`, so clients retried into an overloaded service.
5. Check this too: 3 retries gives at most 4x amplification. 1.8M tokens in 20 minutes means something else multiplied the calls. Likely candidates are nested retries (SDK × orchestrator) or one mint per work item. Find this in the logs before you size limits.

## Mint contract

**Request**
- `POST /v1/tokens` requires an `Idempotency-Key` header (UUID, max 64 chars). Without it the server returns `400 idempotency_key_required`.
- The SDK generates the key once per logical mint and reuses it on every retry.
- The body names the scope, subject, and `ttl_seconds`. The server enforces a max TTL (for example 1h) and a default (for example 15 min).

**Idempotency semantics**
- The server stores `(tenant_id, key) → request fingerprint + response` for 24h.
- The server writes the key and the mint in one transaction. A mint that succeeds but times out is therefore always replayable.
- Replay with the same key and body returns the original token with the same status and the header `Idempotent-Replayed: true`. It does not count against the rate limit or the outstanding quota.
- Same key with a different body returns `422 idempotency_key_reuse`.
- Same key while the first call is still running returns `409 request_in_progress` with `Retry-After: 1`.
- Scope the key per tenant. Never share the namespace across tenants.

**Reuse instead of re-mint**
- Mint is idempotent on `(tenant, subject, scope)` while an unexpired token exists. The server returns that token, or the SDK caches it until 80% of its TTL.
- A nightly batch should hold one token per worker, not one per item.

**Responses**
- `201` for a new token and `200` for a replay.
- `429` means the tenant is over a limit. The body has `error: rate_limited | outstanding_quota_exceeded | daily_quota_exceeded`. It also carries `Retry-After` and `RateLimit-Policy` / `RateLimit` headers (IETF draft).
- `503` means the service is shedding load. It also carries `Retry-After`, with jitter added server-side.
- Both responses state the limit that fired, so the customer can act.

## Limits

Three layers. Set the numbers from p99 legitimate per-tenant mint rate ×3. The values below are placeholders.

1. **Per-tenant rate (token bucket).** Example: 20/s sustained, burst 100. Applies to new mints only. The default is set per plan and can be overridden per tenant.
2. **Per-tenant outstanding quota (live, unexpired, unrevoked).** Example: 10,000. This is the control that would have stopped the 1.8M. It bounds storage and capacity no matter how fast the tenant mints.
3. **Per-tenant daily mint quota.** Example: 500k. This is a backstop and an alert source.

Service-wide protection, so one tenant cannot starve the others:
- Use a per-tenant concurrency limit (bulkhead) inside the token service, so an over-limit tenant gets `429` without using shared workers or DB connections.
- Cap any single tenant at a fixed share of capacity (for example 25%). Use fair queuing when over capacity.
- Reject at the edge before the DB. Admission control checks the limiter before any write.
- Reserve capacity for existing-token validation and refresh over new mints. A shed mint is recoverable, but failed validation breaks live traffic.
- Add a per-tenant **kill switch** (set mint limit to 0) that operators can flip without a deploy.

## SDK rules

- Retry only calls that carry an idempotency key.
- Use exponential backoff with full jitter.
- Honor `Retry-After`. Never retry a `429` before it expires.
- Count total attempts across all layers: one retry budget, set once. Do not stack the SDK's retries on the orchestrator's retries.
- Add a retry budget: retries ≤ 10% of recent requests per client.
- Add a circuit breaker: open after N consecutive timeouts or 503s, then probe.
- Set an overall deadline per logical mint. Set the per-attempt timeout above the server's p99.
- Add a client-side limiter on mint to match the server policy.

## Observability and alerts

- Per tenant: mint rate, outstanding tokens, `429` count, replay rate.
- Minted-to-used ratio. Alert when it falls below about 10% over 10 minutes with volume above a floor. This would have paged on this incident in the first minutes.
- Alert at 80% of the outstanding quota and 80% of the daily quota.
- Service: shed rate, queue depth, DB saturation, per-tenant capacity share.
- Expire unused tokens fast (short TTL). Run a cleanup job and revoke on batch end.

## Rollout

1. **Day 1:** per-tenant rate limit and kill switch. Add the minted-to-used alert.
2. **Week 1:** idempotency keys on the server, optional at first. Release the SDK with key reuse, the retry budget, and `Retry-After` handling. Add the outstanding quota in log-only mode.
3. **Week 2:** enforce the quotas. Clients without a key get a stricter default limit and a deprecation warning header. Then require the key by a published date.
4. **Before enforcing:** replay the incident (1.8M mints in 20 minutes) in staging. Check that the offending tenant gets `429` and the other tenants see no `503`. Also run a network-blip chaos test and check the token count equals the logical mint count.

## Open questions

1. Which layer multiplied the calls? Check SDK and orchestrator retry configs and the per-item mint code path.
2. Should the nightly batch get a dedicated bulk-mint endpoint or a single token per job?

Next: pull the offending tenant's request logs for the 20-minute window and count distinct `(subject, scope)` against total mints. That tells you whether duplicates (retries) or distinct work items caused the volume.