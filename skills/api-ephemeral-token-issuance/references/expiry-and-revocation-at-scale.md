# Expiry and revocation at scale

Contents: expiry authority, store TTL behavior, time-bucketed storage, clock skew, synchronized expiry, derived state, revocation records, propagation and latency, failure behavior.

## Expiry authority

`exp` checked at validation decides. A store deleting an expired row is cleanup, and every store below deletes late. A design that skips the `exp` check because "the row is gone by then" accepts expired tokens for as long as the store lags.

## Store TTL behavior

| Store                                       | What its TTL does                                                                                                                                                                                                                          | Consequence                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| DynamoDB TTL                                | Deletes expired items "typically within a few days after their expiration", without consuming write throughput; expired items still appear in reads until deleted, and the docs recommend filter expressions on Scan and Query             | Compare `exp` on every read; size storage for days of dead rows                                                        |
| Redis `EXPIRE`                              | Expires keys passively when a client touches an expired key, and actively by periodically sampling keys with an expiry; replicas do not expire keys themselves but wait for the `DEL` the primary emits                                    | Memory holds dead keys until sampled; check replica read behavior for your version before reading tokens from replicas |
| Cassandra with TimeWindowCompactionStrategy | Built for TTL time series: drops whole SSTables once everything in them expired; the docs advise about 20-30 windows over the TTL and warn that out-of-order writes, read repair and `USING TIMESTAMP` mix old and new data in one SSTable | Write token rows in time order, never re-write old rows; pick the window from the max TTL                              |
| Relational table                            | No native TTL                                                                                                                                                                                                                              | Partition by time bucket and drop partitions; never `DELETE ... WHERE exp < now()` over hundreds of millions of rows   |

## Time-bucketed storage

- One partition, table or keyspace per hour (or per max-TTL fraction) of expiry time.
- Insert each token into the bucket of its `exp`.
- Drop a bucket whole once its end plus the skew budget has passed. One drop replaces millions of deletes and their tombstones.
- Keep the number of live buckets small: max TTL divided by bucket width.

## Clock skew

- Validators accept `exp` up to a small leeway (30-60 s is a common setting) and reject `nbf` in the future beyond it. Do not apply that check to `iat`: under a fresh tenant or org record the mint node stamps `iat` up to one leeway ahead, and `iat` only carries the token's generation.
- Run time sync on mint nodes and validators, and alert on drift above half the leeway.
- Keep the shortest TTL at least ten times the leeway.

## Synchronized expiry

Tokens minted in a burst expire in a burst, and their re-mints hit the mint path together.

- Re-mint at about two thirds of TTL plus random jitter.
- Optionally add a few percent of random jitter to `exp` itself at mint.
- Watch the mint rate one TTL after any large fleet start.

## Derived state

Tokens leave things behind: sessions, locks and leases, temp resources, presigned URLs. Expire them by the same rule:

- Tag each with `run_id` and its own `exp`, never longer than the token that created it.
- Enforce its `exp` where it is used, like the token.
- Reclaim it by bucketed drop or a sweeper keyed on runs with no live token. The sweeper only frees space, it never decides validity.

## Revocation records

```
{ "key": "run:run_8812",   "not_before": "2026-12-01T10:10:11Z", "drop_after": "2026-12-01T10:16:41Z" }
{ "key": "parent:key_77",  "not_before": "2026-12-01T09:58:30Z", "drop_after": "2026-12-01T11:59:00Z" }
{ "key": "tenant:t_19",    "not_before": "2026-12-01T09:00:30Z", "drop_after": "2026-12-01T11:01:00Z" }
```

Examples assume a 2-hour max TTL and a 30 s leeway. A validator rejects a token when any key it carries (`run`, `gid`, `sub`, every `anc` entry, `tid`, org or project node, `jti`) has a record with `not_before` later than the token's `iat`.

- `not_before` = write time + the clock leeway. A mint node whose clock runs a few seconds fast stamps `iat` later than true time; without the margin, tokens it minted just before the kill escape the record. AWS's session revocation sets its cutoff about 30 seconds into the future for the same reason.
- `drop_after` = `not_before` + max TTL + leeway, or the latest `exp` of the tokens it targets + leeway when known. Validators accept `exp` up to the leeway, so a record dropped at exactly max TTL lets the last tokens through.
- A tenant or parent record also stops tokens minted before it; tokens minted after it pass again. To block new mints too, disable the parent credential itself.
- Record size per key is fixed; list size is revocations per window, independent of tokens ever minted.

## Propagation and latency

| Mechanism                                                 | Typical revocation latency             | Cost                                        |
| --------------------------------------------------------- | -------------------------------------- | ------------------------------------------- |
| Central check per request (opaque store or introspection) | as fast as the cache TTL, down to none | a read per request                          |
| Push (pub/sub fan-out, streamed snapshot)                 | seconds                                | a stream per validator, replay on reconnect |
| Pull (poll a revocation endpoint)                         | poll interval                          | simple, slower                              |
| TTL only                                                  | the token's remaining lifetime         | none                                        |

Publish the latency as a number in the security docs, measured end to end.

## Failure behavior

- Validator lost its feed longer than the latency budget: fail closed for the affected tenants or route their requests to a central check. Serving from a stale list silently breaks the published number.
- Mint path down: already-minted signed tokens keep working until `exp`. New runs wait or fail to start; they never fall back to the parent credential inside the sandbox.
- Revocation path down: the incident runbook still has two levers, removing a signing key (kills everything it signed) and disabling the parent credential.

## Compromise response

1. Write a `parent` record. Tokens carry their whole ancestor chain, so every descendant minted before the cutoff dies, at any delegation depth.
2. Rotate or disable the parent credential so it cannot mint again.
3. Query the mint log and request logs for every token whose ancestor chain contains the credential.
4. If a signing key leaked, remove it from the validator key set; every token it signed fails.
