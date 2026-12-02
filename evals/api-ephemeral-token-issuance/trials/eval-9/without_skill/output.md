# Recommendation: opaque tokens in Postgres. You need none of the three.

## Verdict

| Option | Need it? | Why |
|---|---|---|
| Biscuit | No | Its value is offline attenuation by token holders and verification without calling you. Your customers mint tokens through your API, and one gateway verifies them. |
| Kafka revocation stream | No | It solves pushing revocations to many verifiers or regions. You have one gateway and about 20 tokens/s. |
| Per-region signing keys | No | You have one region. With opaque tokens there are no signing keys at all. |

## What to build

1. **Token format.** Use `fh_<env>_<43 chars base64url of 32 random bytes>`. The `fh_` prefix lets GitHub secret scanning and your own log scrubbers spot leaks.
2. **Storage.** Add a `api_tokens` table with these columns:
   - `id`
   - `org_id`
   - `token_hash` (SHA-256, unique index)
   - `name`
   - `scopes` (jsonb)
   - `created_by`
   - `created_at`
   - `expires_at`
   - `revoked_at`
   - `last_used_at`
   - `kind` (`ci` or `agent`)

   Store only the hash. SHA-256 is fine because the input is 256 bits of entropy, so you don't need bcrypt or argon2. Show the secret once, at creation.
3. **Mint endpoint.** `POST /v1/tokens` takes `scopes`, `ttl` and `name`.
   - Enforce a TTL between 15 minutes and 2 hours server-side.
   - Require the caller's scopes to be a superset of the requested scopes, so tokens can never widen privilege.
   - Mint only with a human or admin credential, never with another token. If agents must mint later, add an explicit `tokens:mint` scope that is never granted by default.
   - Cap active tokens per org (for example 500) and rate-limit minting per org.
4. **Scopes.** Use `resource:action`, optionally constrained to ids, for example `forms:read`, `submissions:write` and `forms:read:form_123`. Keep a short, fixed list and document it. Agent tokens get the narrowest set and no admin scopes.
5. **Verification in the gateway.**
   - Hash the presented token and look it up by `token_hash`.
   - Reject if `revoked_at` is set or `expires_at` has passed. Compare with the DB clock, or UTC everywhere.
   - Put an in-process LRU in front of the lookup with a 10 to 30 second TTL.
   - Make revoke evict the cache entry. With one gateway instance, revocation is then instant. With several instances, a 10 second cache TTL is your bounded revocation lag. If that's too slow, use Postgres `LISTEN/NOTIFY` before anything heavier.
   - Batch `last_used_at` updates (once per minute per token). Never write on every request.
6. **Revocation.** Offer `DELETE /v1/tokens/{id}` and "revoke all for org" and "revoke all by creator". Expiry is the safety net, since the longest token lives 2 hours.
7. **Hygiene.**
   - Write an audit log for mint, revoke and failed use.
   - Add a nightly job that deletes tokens expired more than 30 days ago.
   - Return `401` for unknown, expired and revoked tokens with identical bodies and timing-similar paths. Return `403` for insufficient scope.
   - Never log full tokens. Log the `id` or the first 8 characters.

## Four-week plan

| Week | Work |
|---|---|
| 1 | Schema, mint and list endpoints, hashing, scope-subset check, TTL bounds |
| 2 | Gateway middleware, cache, revoke, scope enforcement on existing routes |
| 3 | Rate limits, audit log, cleanup job, log scrubbing, docs, CI example |
| 4 | Pilot with one agent integration and one CI customer, plus buffer |

## Tests that matter

- Token expiring exactly at the boundary, and 1 second either side
- TTL of 14 minutes and 121 minutes (must be rejected)
- Revoked token, with the cache warm and then with it cold
- Mint request asking for a scope the caller lacks
- Empty or nil scopes, and an unknown scope string
- Token from org A used on org B's resource
- Concurrent mint and revoke
- Database down (decide fail-closed, and test it)

After writing these, break the code on purpose (drop the expiry check, drop the org check) and confirm a test fails each time.

## When to revisit

- **Biscuit (or macaroons):** customers or agents need to hand sub-tokens to third parties with narrower rights, without calling you. Or several independent services in different trust domains must verify tokens without sharing a database.
- **Event stream for revocation:** you run many gateway instances or regions that need revocations pushed. Try Postgres `LISTEN/NOTIFY` or Redis pub/sub first. Kafka only makes sense if you already operate it.
- **Signed tokens and per-region keys:** you go multi-region active-active and a cross-region DB lookup on the hot path becomes too slow. Then use JWTs signed with EdDSA, a `kid` header, and a revocation denylist.

To keep that door open:
- Keep the token prefix versioned (`fh_v1_...`).
- Keep scopes as structured data rather than a free-form string.
- Keep minting behind one service function.

## Assumptions to check

- Verification volume is unknown. A hash-indexed primary-key lookup behind a cache handles thousands of requests per second on a normal Postgres, so this holds unless you expect far more.
- I assumed a single gateway process or a few instances sharing one database.
- If a customer requires offline verification or delegation, tell me. That is the one case that changes this recommendation.