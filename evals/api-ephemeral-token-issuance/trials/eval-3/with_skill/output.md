# Tessellate run-token revocation design

I read the skill and its references: `expiry-and-revocation-at-scale.md`, `scale-sizing.md`, `token-format-decision.md` and `sandbox-run-pattern.md`. I didn't run anything or touch your code. Your mint rate, claim set and run lengths are unknown, so the numbers below are proposed targets and the open questions are at the end.

## 1. Invariant audit of your plan

| # | Invariant | Verdict | Why |
|---|---|---|---|
| 3 | A kill switch must cover the token (run, parent chain, tenant) | ❌ Violated | A `jti` set kills one token at a time. At 2am you would have to find every `jti` the run held. Nothing stops the run from calling `POST /tokens` again for a fresh token, because mint doesn't check the list. |
| 4 | Every record must drop once no matching token is still accepted | ❌ Violated | "Never remove entries" is the exact failure the invariant names. Every `jti` is dead after `exp` plus leeway, which is about 1h01m for you. After that it is dead memory on every validator. |
| 2 | Validators check `exp` on every request | ⚠️ Unknown | I assume you check it, since you use JWTs. Confirm it, and confirm the check doesn't depend on the Redis entry. |
| 5 | Run tokens don't carry the mint permission | ⚠️ Unknown | Check that tokens from `/tokens` can't call `/tokens`. |
| 6 | The parent credential stays outside the sandbox | ⚠️ Unknown | If the customer's key sits next to the agent, the agent can mint after any revocation. |
| 7 | Empty scope means no access | ⚠️ Unknown | Part of mint. I didn't review it here. |

Three design problems come on top of the invariants:

- **Central Redis read on the hot path.** Checking a Redis set from about 3,000 pods in 6 regions means a cross-region round trip per request, or per-pod caching that adds unmeasured revocation lag. The set also becomes a single dependency for every API call. If it is down, you either fail open (no revocation) or fail closed (API outage).
- **No fail-closed rule.** Your plan doesn't say what a pod does when it can't reach the list.
- **No published latency.** At 2am you couldn't answer "how fast does a kill take?"

Your 2am incident also shows a gap outside revocation: the agent could delete files with a plain run token. See step 8.

## 2. Revocation model: generation records

Revoke by key and cutoff time, not by token. A record is `{key, not_before, drop_after}`, meaning "reject any token under `key` issued before `not_before`".

**Claims each token must carry.** All must be signed claims, so the validator can match them without a lookup:

| Claim | Kill switch it enables |
|---|---|
| `jti` | One token (rare) |
| `run` | One agent run (the 2am case) |
| `gid` | A job spanning several sandboxes |
| `sub` + `anc` | A credential and every descendant at any delegation depth |
| `tid` | A whole tenant |
| Org or project nodes in the grant | A project-level kill |
| `iat`, `exp`, and `nbf` if used | Generation and expiry |

**Validator rule.** After signature, `aud` and `exp` (with 30 s leeway), reject the token if any of its keys has a record with `not_before` later than the token's `iat`. This is a handful of in-memory map lookups per request.

**Record fields:**

```
{ "key": "run:run_8812",  "not_before": <write time + 30s>, "drop_after": <see below> }
{ "key": "sub:key_77",    "not_before": ...,               "drop_after": ... }
{ "key": "tid:t_19",      "not_before": ...,               "drop_after": ... }
{ "key": "jti:...",       "not_before": +infinity,         "drop_after": token exp + 30s }
```

- **`not_before` = write time + clock leeway (30 s).** A mint node with a fast clock can stamp `iat` slightly in the future. Without the margin, tokens it minted just before the kill escape the record. AWS STS does the same thing.
- **`drop_after` = `not_before` + max TTL (1h) + leeway (30 s), about 61 minutes.** When the target's latest `exp` is known, use that `exp` plus leeway instead. Never drop at exactly max TTL, because validators accept `exp` up to the leeway.
- **List size is revocations per hour, not tokens ever issued.** Even 100k revocations in a window is a few MB in memory per pod.

## 3. Mint must read the same list

Without this, a killed run re-mints its way back.

- A revoked credential (`sub` or any `anc`) cannot mint. Return 403.
- While a `run` or `gid` record is live, mint refuses that `run_id` or `grant_id` with 403 `run_revoked`.
- Under a tenant or org record, the mint node stamps `iat` and `nbf` no earlier than `not_before`, so new tokens aren't dead on arrival. Validators then apply the future-time check to `nbf`, not `iat`. Check how your JWT library treats `iat` in the future, because many reject it by default.
- To stop a credential minting for good, disable the credential itself. A tenant record only kills tokens minted before it.

## 4. Where records live and how they reach 3,000 pods

**Source of truth.** Keep one small authoritative store in a primary region. Redis is fine for this role if you:

- store one key per record with `EXPIRE` set to `drop_after`;
- add a sorted set indexed by `drop_after`, trimmed with `ZREMRANGEBYSCORE`;
- never read it per request.

Redis `EXPIRE` is lazy and sampled, so validators must compare `drop_after` themselves instead of trusting key presence.

**Distribution.**

1. A regional relay tier of a few replicas per region, subscribed to the source of truth. This avoids 3,000 connections to one Redis.
2. Each pod holds a stream (pub/sub or streamed snapshot) to its regional relay and keeps the list in memory.
3. Each record carries a monotonic version. On reconnect, a pod asks for "records since version N", with a full snapshot as fallback.
4. A pull fallback every ~10 s from the relay (3,000 pods is ~300 req/s of tiny reads, which is trivial). It covers a broken stream.

**Fail closed.** If a pod's feed is staler than the latency budget, the pod falls back to a central or regional check. If that is also unreachable, it rejects run tokens for the affected tenants. It never silently serves a stale list.

**Published latency.** My proposed target is a revoked run token rejected on every pod within **10 s p99** after the write, with the 30 s `not_before` margin on top for clock skew. Measure it end to end in staging and publish the measured number in your security docs.

**Hard-failure levers.** If the revocation path is down, the runbook has two: remove a signing key from the validator key set (every token it signed dies with `unknown_kid`) and disable the parent credential.

## 5. Revocation API

```
POST /v1/runs/{run_id}/revoke          # customer-callable, scoped to own tenant
POST /v1/grants/{grant_id}/revoke
POST /v1/credentials/{id}/revoke       # cascades through anc chain
POST /v1/tenants/{tid}/revoke          # internal / incident only
```

- Return `{key, not_before, drop_after, propagated_by}` so the caller sees when the kill is effective.
- Make it idempotent.
- Give customers self-serve run revocation with a dedicated `tokens:revoke` permission. Last night the customer called you at 2am. With this endpoint they could have killed the run in seconds without you.
- Validators return 401 `token_revoked` versus `unknown_kid`. Orchestrators re-mint only on `unknown_kid`, never on `token_revoked`.

## 6. Run lifecycle and teardown

- **Mint and inject.** The trusted orchestrator mints with `run_id` in the claims, and the parent credential never enters the sandbox. Prefer a host egress proxy that adds the `Authorization` header, so the token never enters the sandbox. Otherwise use a tmpfs file or local metadata endpoint, never an env var.
- **TTL.** 1h is probably longer than needed. Set it to p99 run length plus 20% and re-mint at about two thirds of TTL with jitter. A shorter TTL also shortens every record's life. Run length is open question 2.
- **Teardown.**
  - Token held only by the egress proxy: drop it from the proxy, no record.
  - Token readable by agent code: stop re-minting, then write the run record with `drop_after` = latest `exp` plus leeway. Use max TTL if a re-mint may be in flight.
  - Skip the record only when the run's latest `exp` is closer than your revocation latency.
- **Teardown record volume.** If teardown writes a record per run, `V` approaches your mint rate and the list grows to about rate × mean remaining lifetime. That is fine at hundreds of runs per second, but not at 10k+. Moving to the egress proxy removes the problem.

## 7. Migration: tokens already issued

Tokens minted before the change probably lack `run`, `gid` and `anc`.

1. **Now.** Ship validators that apply `jti`, `sub` and `tid` records, if those claims exist today. This gives you a tenant-wide lever immediately, and it is the lever you lacked at 2am.
2. **Then.** Ship the new claims in mint. Old tokens age out within 1h.
3. **Last.** Turn on the mint-side checks.

## 8. Reduce blast radius before revocation matters

Not strictly revocation, but it is what the incident exposed:

- **Per-run budget on the gateway, keyed by `run_id`:** writes, deletes and resources touched. A prompt-injected agent deleting files should trip a limit and fail with a named error. The orchestrator then decides whether to kill the run.
- **Don't grant delete by default.** The permission ladder is `read` < `write` < `own`, where `own` adds delete. A run token needs `own` only when the customer asked for it, and mint should reject a grant wider than the parent's.
- **Alert on anomalous delete rate per run.** An alert could have paged someone at the first deletes instead of after the customer's call.

## 9. Format and keys

You already use signed self-contained tokens, which is the right rung for 3,000 pods in 6 regions. Keep it.

**Ranking line:** with several regional validators, `signed > hybrid > opaque + store > capability`.

- **RS256 is acceptable but not ideal.** The skill advises avoiding RSA at high mint rates and prefers Ed25519. If mint stays under a few thousand per second, RS256 is fine. Migrate when signing CPU shows up.
- **Key hierarchy.** A KMS-held root wraps short-lived signing keys per region. Mint nodes sign in memory, not with one KMS call per mint. Put `kid` in every token, pin the algorithm per `kid`, and keep a retired key verifiable for one max TTL.
- **Optional hybrid.** An async mint log (claims, no secret) gives you "every token under this credential" for incident audits.

## 10. Gates before this ships

1. **Run kill.** A run kill switch rejects that run's tokens on every pod, in all 6 regions, within the published latency, measured in staging. A re-mint for that `run_id` returns 403 `run_revoked`.
2. **Cascade.** Revoking a parent credential kills child tokens at delegation depth 2 and 3, and revoked credentials can't mint.
3. **Clock skew.** A mint node whose clock is 20 s fast stamps tokens just before a revocation, and those tokens are still rejected.
4. **Bounded state.** Revocation list size stays flat across a load test that runs longer than max TTL plus leeway. Your original plan fails this gate by design.
5. **Expiry.** An expired token is rejected while its record or Redis row still exists.
6. **Fail closed.** Cut a pod's feed for longer than the budget and confirm it falls back or rejects. It must not serve stale data.
7. **Mutation check.** Remove the `anc` lookup, the mint check and the `not_before` margin one at a time, and confirm a test fails each time.

**Metrics:**

- revocation propagation lag p99
- feed staleness per pod
- list size
- denied mints per parent
- `token_revoked` versus `unknown_kid` counts
- expired-token rejects
- tokens per run (alert above 2 + 1.5 × (1 + elapsed / (⅔ × TTL)))

## Open questions

Each answer could change the design above.

1. What are your peak mint rate today and in 18 months, and what share are re-mints? This sets RS256 versus Ed25519 and the teardown record rate.
2. What are the median, p99 and longest run? This sets whether 1h is right.
3. Who mints: the customer's backend with a long-lived key, or your hosted orchestrator? Where does the agent run relative to that key?
4. What revocation latency do you accept: sub-second, seconds or minutes? I assumed ~10 s.
5. What claims do the current tokens carry (`sub`, `tid`, a run identifier)? This sets the migration order.
6. Is the tenancy flat accounts, or nested orgs and projects?
7. Who owns the revocation feed on call, and what is the ship date? A hard date with a thin team could justify a smaller first cut: tenant and `sub` records pushed through your existing Redis with pull-only distribution, and the stream tier later.