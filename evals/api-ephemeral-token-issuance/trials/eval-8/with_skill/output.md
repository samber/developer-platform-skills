# Revocation design for Pellucid: 500k runs/s, Ed25519 tokens, 20 min TTL

**Verdict:** the 24-hour retention is the bug, and revoking every teardown with a pushed record is the structural problem. Cut retention today to unblock the validators. Then stop writing a record for most teardowns by keeping the token out of agent reach. I read `SKILL.md` and its references on expiry/revocation, the sandbox run pattern and scale sizing.

## 1. Invariant audit

| # | Invariant | Verdict |
|---|---|---|
| 4 | Records must drop once no matching token is still accepted: max TTL plus leeway after `not_before`. | **Violated.** 24 h retention against a 20 min TTL. A record is useless after ~20.5 min, so about 98.6% of the list is dead weight. |
| 3 | Every token must be revocable by a covering kill switch. | Met, but the cost is the problem. |
| 2 | Validators check `exp` on every request. | Unknown. Confirm this. |
| 5, 6, 7 | No mint permission in the sandbox, parent credential outside it, empty scope means no access. | Unknown. Confirm these. |

"To be safe" is a rationalization, not a control. A record past `not_before + max TTL + leeway` can never match an accepted token. It only costs memory.

## 2. The numbers

I assumed about 50 bytes per record (my assumption, not a measurement).

| Design | Records per validator | Memory |
|---|---|---|
| Today: 24 h retention, 500k/s × 86,400 s | **~43 billion** | ~2 TB |
| Retention capped at 20 min TTL + 30 s leeway (hotfix) | ≤ ~615M | ~30 GB |
| Run record kept until the run's latest `exp` + leeway. At teardown after a median 4 min, ~16.5 min of life remain. | ~495M | ~25 GB |
| TTL cut to ~5 min with re-mint | ≤ ~165M | ~8 GB |
| **Teardown writes no record (egress proxy)** | **~0**, only incident records | flat |

- **Live runs:** ~120M at the median.
- **Live signed tokens:** ~600M. They cost nothing to store, because validators check them statelessly.
- **Feed load:** at 500k records/s, every validator must also ingest ~25 MB/s of fan-out, forever.

The skill's scale-sizing reference says this directly. When revocations per second approach the mint rate, the list "re-creates the store problem in memory". Tuning lifetimes shrinks the list but does not remove it. Only the fix in section 3 does.

## 3. The design

### 3a. Unblock now (hours)

1. Set `drop_after = not_before + 20 min + 30 s leeway` on every new record.
2. Purge every existing record older than that. This is safe: every token it could match has already expired, and `exp` is checked on every request.
3. Alert on list size. It should plateau at a computed bound, not grow.

This is a one-line change and removes ~70x of the state.

### 3b. Fix the structure: don't revoke what the agent cannot copy

The skill's teardown rule is the key. Whether a record is needed depends on who can read the token.

| Where the token lives | Teardown action |
|---|---|
| **Held only by a host egress proxy.** The proxy adds the `Authorization` header and the sandbox never sees the token. | **No record.** Drop the token from the proxy, stop re-minting, destroy the sandbox. The token is disabled because nobody can use it. |
| Bound to a non-exportable key (vTPM, HSM, sidecar), with a short proof window and a server nonce or replay check. | No record. Destroy the key. |
| In env, a file or a metadata endpoint that agent code can read. | Write the run kill switch, because the agent may have copied the token. |

Target the first row. A host-side egress proxy needs these properties:
- It restricts traffic to your API hostnames.
- It looks up the token by per-sandbox socket or namespace identity, never by a request header.
- It speaks plain HTTP to the sandbox and originates TLS itself, with no MITM CA inside the sandbox.

That meets Security's requirement. Every teardown ends with its token disabled, and the control is "unreachable plus dropped", not "a record on 500k/s fan-out". Put that wording in the security doc so the requirement is satisfied explicitly.

### 3c. Kill switches stay, but only for incidents

Keep generation revocation for everything else: a record `{key, not_before}` keyed on `run`, `grant`, `parent` or ancestor chain, or `tenant`. Tokens carry `run_id`, `grant_id`, the full ancestor chain, `tid` and `iat`.

- **`not_before`:** now + leeway, so a mint node with a fast clock cannot stamp tokens past the cutoff.
- **`drop_after`:** the latest `exp` of the targeted tokens + leeway. If a re-mint may be in flight, use `not_before` + max TTL + leeway.
- **Mint check:** mint refuses a revoked `run_id` or `grant_id` with 403 `run_revoked`. A killed run cannot re-mint its way back.
- **401 causes:** validators return `token_revoked` or `unknown_kid`. Orchestrators re-mint only on `unknown_kid`.
- **List size:** it now tracks incidents and anomalies per window, not tokens ever issued.
- **Fallback for readable tokens:** if some sandboxes cannot use the proxy yet, they alone write a run record with a tight lifetime. Order the migration by traffic share.

### 3d. Shorten the TTL to match the workload

A 20 min TTL with a 4 min median run leaves ~16 min of live token after most teardowns. The skill says to set TTL to p99 run duration plus margin, and for long tails to base it on the median and re-mint.

- Candidate: **5–6 min TTL**, re-mint at ~⅔ TTL with jitter, orchestrator-side only.
- The floor is 10× leeway: 30 s leeway allows 5 min, and 60 s needs 10 min.
- Benefits: a smaller leak window, a smaller incident-record lifetime, and a smaller worst-case list for any sandbox that still needs a record.
- Cost: more mints. Most runs still need one token. Only the tail re-mints, and ~500k/s is cheap for in-memory Ed25519 signing.
- Re-mint alert: tokens per run above 2 + 1.5 × (1 + elapsed / (⅔ × TTL)).

### 3e. Rest of the stack (confirm each already holds)

- **Format:** signed self-contained token with generation revocation is right at this rate. Keep Ed25519 with a KMS-rooted hierarchy of short-lived signing keys per region or mint shard. Sign in memory, with no KMS call per mint. Put `kid` in every token and keep a retired key verifiable for one max TTL.
- **Mint:** `POST /v1/tokens` needs an explicit `tokens:mint` permission. It rejects widening grants with 403 and never narrows silently. Ephemeral tokens do not carry the mint permission.
- **Expiry:** `exp` is the only expiry authority. No timer or job per token.

## 4. Published numbers

| Item | Value |
|---|---|
| Revocation latency (incident kill switch) | Seconds via push, plus pull fallback. **You must measure this end to end and publish the number.** |
| Teardown disable latency (proxy path) | Immediate: the token leaves the proxy. |
| Stale feed | A validator whose feed is older than the latency budget fails closed for the affected tenants or uses a central check. |
| Max wrongly-accepted window | A copied token lives until `exp` (≤ ~5 min after 3d) unless a record exists. |

## 5. Gates

1. **Bounded state:** run a load test longer than max TTL at full rate. List size must stay flat (target: incident-level, near zero for proxy-path runs).
2. **Expiry:** an expired token is rejected while its record or row still exists.
3. **Revocation:** a run kill switch rejects that run's tokens on every validator within the published latency, and a re-mint for that run is refused.
4. **Proxy path:** after teardown, the token is absent from the sandbox filesystem, env and memory dump. A canary with the real prefix is caught by the secret scanner.
5. **Feed:** alert on validator list size, feed staleness, propagation lag p99, expired-token rejects (clock or re-mint bugs) and mint rate one TTL after a fleet start.

## 6. Questions that could change this

1. **Where is the token readable today?** Env var, file, metadata endpoint or proxy. This decides how many sandboxes still need a record.
2. **What are p99 and max run length?** This sets the TTL and re-mint cadence in 3d.
3. **What revocation latency may Security tolerate?** Under ~1 s forces a central check. A few seconds allows push.
4. **How many validators, in how many regions or edges?** This sets fan-out cost and whether third parties verify offline.
5. **Who mints?** Your orchestrator, customer backends, or agents minting sub-agent tokens. The last case may need capability tokens.
6. **How many engineers will be on call for the revocation feed?** A thin team strengthens the case for the proxy approach, which removes the high-volume feed.

## 7. Order of work

1. **Today:** apply 3a (cap `drop_after`, purge old records, add the size alert). This is the OOM fix.
2. **This sprint:** ship the egress proxy for the highest-traffic sandbox type. Stop writing teardown records for it and document the control for Security.
3. **Next:** lower the TTL with re-mint (3d). Migrate the remaining injection paths down the ladder from env var toward proxy.
4. **Ongoing:** run the gates above, and publish the measured revocation latency.