# Lumora token-minting: spec review and permission model

I read the `api-ephemeral-token-issuance` skill and its `permission-scope-model` and `mint-api-contract` references, then audited the PM's spec against them. The skill's clarifying questions are still unanswered, so the assumptions are stated at the end.

## 1. Invariant audit: what to change in the spec

| # | Spec line | Violates | Failure scenario | Fix |
|---|---|---|---|---|
| 1 | "Drop the extra scopes and return a token" | Mint contract rule "reject, never silently narrow" | A caller asks for `project_8812_write` and `project_9001_read` but only holds read on 9001. It gets a token with 9001 missing. The agent run fails mid-task with a 403 nobody can trace to the mint call. Probing is also invisible: there is no denial metric, because nothing was denied. | Return 403 `grant_exceeds_parent` naming the offending pair. Mint nothing. |
| 2 | "Omitted scopes default to the caller's full access" | Invariant 7 (omitted means no access) and the least-privilege purpose of ephemeral tokens | A client bug, such as a dropped field, a typo'd key, or an SDK that serializes `undefined` as absent, mints a full-access token. The leaked sandbox token is then worth the parent key's whole reach. | Omitted or empty `grants` returns 400 `invalid_grant`. Validators also treat an empty grant as deny. |
| 3 | `*` means "everything" | Skill step 2: `all` semantics must be defined and bounded | It is undefined whether `*` covers projects created after mint, and whether it is bounded to the tenant or the parent's grant. It also becomes the easy path for every integrator: ask for `*` and be done. | Drop the string. Use a hierarchy node instead (section 2). If you keep a wildcard, it gets the rules below. |
| 4 | Flat strings `project_8812_read` | Skill step 2: never a flat list | 4,000 projects × 3 verbs = 12,000 strings. A token or header carrying them is rejected by proxies. Parsing is also fragile: underscores in IDs, and verb implication (does `admin` include `write`?) is undefined. | Two axes: permission × resource path. |
| 5 | Not specified | Invariants 3, 4, 5, 6; the contract fields | No TTL, run binding, revocation, idempotency, or mint-permission rules. | Section 4 gives the minimum set. |

Two further points:

- **Existence leak.** Project IDs are small integers (`8812`, `9001`). A caller can enumerate other tenants' projects through the error text. "Project does not exist" and "project is not yours" must return the same 403 body. The offending pair is the caller's own input echoed back, so it adds nothing.
- **Invariant 1 holds only if attenuation is enforced.** Silent drop looks safe because the token never exceeds the parent. That is only the case if the filter is correct, and the filter's behavior, including edge cases like "all requested scopes dropped", is unspecified. Today the empty case would hit your default in row 2 and widen to full access.

## 2. Proposed permission model

### Axes

- **Permission** is a ladder: `read` < `write` < `admin`. Granting the highest verb implies the lower ones.
  - `admin` adds delete, share and permission changes, as in the skill's `own` rung.
  - `admin` never includes `tokens:mint`. That is a separate permission (section 4).
- **Scope** is a resource path on Lumora's real hierarchy: `org:<id>` > `project:<id>` > `dashboard:<id>`. A grant on a node covers all its descendants.
  - Match whole path segments, so `project:88` never covers `project:8812`.

### Grant shape

```json
POST /v1/tokens
{
  "ttl_seconds": 900,
  "run_id": "run_8812_nightly",
  "grants": [
    { "permissions": ["write"], "scopes": ["org:o_77/project:8812"] },
    { "permissions": ["read"],  "scopes": ["org:o_77/project:9001/dashboard:d_5"] }
  ]
}
```

Replaces `project_8812_write` and `project_9001_admin`. The two axes cost N + M instead of N × M.

### Attenuation rule

Every (verb, resource) pair in the child grant must be covered by some parent entry. The parent entry needs a verb that implies it, and a scope that equals the resource or is one of its ancestors.

| Parent (caller's key) | Child request | Result |
|---|---|---|
| `admin` on `org:o_77` | `write` on `project:8812` | ✅ |
| `read` on `project:8812` | `write` on `project:8812` | ❌ 403: verb widened |
| `write` on `project:8812`, `project:9001` | `read` on the whole org | ❌ 403: scope widened |
| `read` on `project:8812` | `read` on `project:5555` (another tenant) | ❌ 403, identical body to "not found" |
| anything | `grants: []` or omitted | ❌ 400 `invalid_grant` |

- Implement it as one pure function and property-test it. The check is a path-prefix test with a hash lookup per child entry, not a scan of every parent project.
- Evaluate the parent's grant at mint time. The parent's grant lives server-side in the key record, never in the token.

### `*` / "everything"

- **Preferred: no wildcard.** The tenant-wide grant is `scopes: ["org:o_77"]`. It is explicit, auditable and bounded by construction.
- **If product insists on `*`**, ship these rules:
  - `*` means everything in the parent's own org or tenant, never beyond it.
  - Only a parent whose own grant is org-wide or tenant-wide can mint it.
  - A parent holding an explicit project list cannot mint `*`, even if the list happens to cover every project today.
  - It is **live**: projects created after mint are covered. Cap the TTL at about an hour and write that in the API reference.
  - Rate-limit it more tightly, and label every audit line when it is used.

### The 4,000-project customer

- **Parent key.** Give it a single org-level grant, not 4,000 entries. Hierarchy coverage handles the rest.
- **Run tokens.** A run needs a handful of projects. Cap an embedded token at 10 entries and 50 scope IDs per entry.
- **Above the cap.** Create a server-side immutable scope set (`scopeset:ss_91@v3`) at mint and reference it from the token. Validators cache it by ID and version, so it needs no invalidation. Never put thousands of IDs in a header.
- **Explicit-list parent.** If a customer really does hold a 4,000-project explicit list, the attenuation check uses a set lookup. It stays O(child entries).

### Compatibility with the PM's strings (optional)

Accept `project_8812_read` only as input sugar:

- Parse with a strict `^project_(\d+)_(read|write|admin)$`.
- Resolve the owning org server-side, normalize to a grant, and echo the normalized grant in the response.
- Cap the sugar at 50 strings.
- Never emit that form in tokens.

If you don't need migration, skip this.

## 3. Mint contract: errors that replace "silently drop"

| Case | Status | Code |
|---|---|---|
| Requested grant exceeds the key, or resource unknown or foreign | 403 | `grant_exceeds_parent`, naming the pair; same body for unknown and foreign |
| Grants omitted or empty, unknown verb, or malformed path | 400 | `invalid_grant` |
| TTL above max | 400 | `ttl_exceeds_max`, stating the max |
| Key lacks `tokens:mint` | 403 | `mint_not_permitted` |
| Mint quota exceeded | 429 | `mint_quota_exceeded`, with `Retry-After` |

- **Response.** It echoes the effective grant, so a caller can diff it against its request.
- **DX alternative to the omit-means-full default.** Keep the "just works" ergonomics without the fail-open:
  - `GET /v1/keys/self/grants` returns the key's own grant.
  - The SDK offers `mint({ grants: await key.grants() })`. The widening is then visible in code review and logged as an explicit full-access request.
  - A quickstart one-liner covers the 90% case. The server never guesses.
- **Escape hatch.** If product still wants an inherit shortcut, make it an explicit opt-in such as `"grants": "same_as_parent"`, never the default for an omitted field. It stays bounded by the parent, has a shorter TTL cap, is labeled in audit, and is counted in a metric. I don't recommend shipping it in v1.

## 4. Minimum additions the spec needs

These come from the skill's invariants. Defaults are mine, pending your answers.

- **Mint permission.** `tokens:mint` is an explicit opt-in on a key type. Existing customer keys don't get it implicitly. Ephemeral tokens do not carry it by default, so a compromised run cannot mint its successor.
- **Parent key stays outside the sandbox.** A trusted orchestrator mints. The sandbox holds only the run token.
- **TTL.** Set it to p99 run length plus margin, with a platform max (default assumption 1 hour). Re-mint from the orchestrator at about two thirds of TTL, with jitter.
- **Expiry.** `exp` is checked on every request. Store TTL deletion is garbage collection only.
- **Revocation.** Each token carries `run_id`, `grant_id`, the parent chain, `org`, the touched projects and `iat`. A kill switch is a record `{key, not_before}` with `not_before` set to now plus the clock leeway. Revoking a key must also kill every token it minted.
- **Idempotency.** Require an `Idempotency-Key` header, with a retry window of minutes.
- **Format.** Default to a signed, self-contained token with generation revocation at 10k+ mints/s. Below about 1k/s with one gateway, opaque plus store is simpler. This depends on the rate.
- **Secret-scanning prefix.** For example `lumora_eph_`.

## 5. Gates before shipping

- **Attenuation property test.** Random parent and child grants never yield a child that exceeds its parent, and every widening case returns 403.
- **Fail-closed tests.** Omitted grants, empty grants and unknown verbs all return 400.
- **No existence oracle.** Unknown and foreign project requests return byte-identical bodies and similar latency.
- **Scale test.** A key with an org-level grant, and a key with an explicit 4,000-project list, both attenuate in constant time per child entry. A 60-ID request returns a scope-set reference.
- **Kill-switch test.** Revoking a run rejects its tokens on every validator within the published latency, and a re-mint for that run is refused.
- **Expiry test.** An expired token is rejected while its store row still exists.
- **Denial metric.** Alert on a parent whose `grant_exceeds_parent` rate spikes, which would be probing. This metric cannot exist under silent drop.

## 6. Assumptions and open questions

I didn't have the skill's clarifying answers, so these assumptions are mine. Please confirm or correct them, because each one changes a later step:

1. Peak mint rate and what share are re-mints. This decides the format and revocation design.
2. Run length (median, p99, longest). This sets TTL; I assumed a 1 hour max.
3. Who mints: a customer backend with a long-lived key, a hosted orchestrator, or agents spawning sub-agents. I assumed a customer backend or orchestrator, one level deep.
4. Validator topology (one gateway vs. regions or edge) and the revocation latency you can tolerate.
5. Whether the 4,000-project customer uses org-level keys or explicit project lists.
6. Whether any customer already uses `project_<id>_<verb>` strings anywhere, which decides whether the compatibility sugar is needed.
7. Whether `*` is a hard product requirement or just the PM's shorthand for "whole org".

## Summary for the PM

1. Reject over-asks with a clear 403 instead of dropping them.
2. Require explicit grants, and give the SDK a one-line way to say "same as my key".
3. Express scopes as verb × resource path on org > project > dashboard, so one org-level grant covers 4,000 projects.
4. Replace `*` with the org node, or define its semantics tightly.