# Review of the scope spec and proposed permission model

**Verdict:** don't ship the spec as written. Three of its rules (`*`, silently dropping scopes, defaulting to full access) combine into a privilege-escalation path. The scope format also can't handle the 4,000-project customer.

## 1. Problems in the spec

| # | Spec says | Problem | Fix |
|---|---|---|---|
| 1 | Omitted scopes default to the caller's full access | A forgotten field produces a maximum-privilege token, and a leaked token is as bad as a leaked key. This breaks least privilege. | Require `scopes`. |
| 2 | Extra scopes are silently dropped | The caller can't tell a typo, a revoked permission, or a wrong project ID from success. The failure shows up later as a confusing 403 at use time. It can also confirm which project IDs the key can reach. | Reject with `403 insufficient_scope` and list the denied scopes. Allow partial grants only through an explicit opt-in. |
| 3 | `*` means everything | It is ambiguous: current projects only, or future ones too? It covers org-level and admin actions. A minted token could also mint more tokens. | Remove it. Use an explicit org-level grant, and make token minting non-delegable. |
| 4 | Scopes are `project_8812_read` strings | You can't tell whether 8812 is global or per-org, which is a cross-tenant IDOR risk. There is no org or dashboard level. It's unclear whether `admin` implies `write` and `read`. Parsing is ad hoc. | Use a typed, hierarchical grammar (section 2). |
| 5 | One scope string per project and action | 4,000 projects × 1 scope is about 56 KB, and with 3 actions about 170 KB. That exceeds typical 8 KB header limits and makes JWTs unusable. | Use inheritance and server-side grant sets (section 3). |

## 2. Proposed model

**Resource tree:** `org > project > dashboard`. A grant on a node applies to all descendants, including ones created later. There are no deny rules, so evaluation stays simple.

**Actions** are ordered: `read < write < admin`.
- `read`: view data and dashboards.
- `write`: create and edit dashboards and data.
- `admin`: manage members, settings, and deletion.
- `token:mint` is **not** part of this ladder. Only API keys can hold it, and a token can never carry it.

**Scope grammar** is `<type>:<id>:<action>`, for example:
- `org:42:read`
- `project:8812:write`
- `dashboard:77:read`

Rules:
- Parse with a strict regex. Reject unknown types or actions, wildcards, and malformed strings. Dedupe and canonicalize.
- IDs are always resolved inside the caller's org. A project outside it is treated as "not grantable", with the same error as a nonexistent one.
- Accept the PM's legacy form `project_8812_read` only as an alias for `project:8812:read`, using the same strict regex.
- Prefer non-sequential IDs (UUIDs or ULIDs) for projects and dashboards.

**Mint-time rule:** requested grants must be a subset of what the minting key holds right now. Anything else is rejected, not trimmed.

**Use-time rule:** effective permission is the intersection of the token's grants and the key's current permissions. Revoking the key, or removing its access to a project, takes effect immediately, even for tokens already issued.

**Attenuation:** a minted token may never gain scopes. It can't mint, because that action isn't in its vocabulary. If you later allow narrowing a token into a child token, cap the depth and make the child's TTL no longer than the parent's.

## 3. Handling the 4,000-project customer

Never enumerate projects in the token. Offer three shapes, in order of preference:

1. **Org-level grant.** `org:42:read` covers all 4,000 projects, and future ones. This is the common case.
2. **Project groups.** Customers define named groups (`group:emea-finance`) of projects, and a scope grants an action on the group. This covers "most but not all" without a long list.
3. **Short explicit lists.** Allow up to about 50 resource scopes per request, and return `400` above that.

For tokens whose grant set exceeds a small size, store the grant set server-side. The token then carries only `org`, `grant_set_id`, `exp`, and `jti`, and the server resolves the grants through a cache. This keeps tokens small and makes revocation a single row delete.

## 4. API contract

Request:

```json
POST /v1/tokens
{
  "scopes": ["project:8812:read", "dashboard:77:write"],
  "ttl_seconds": 900,
  "label": "embed-for-user-381"
}
```

Success response:

```json
{
  "token": "…",
  "expires_at": "…",
  "scopes": ["project:8812:read", "dashboard:77:write"]
}
```

Failure response (no token is issued):

```json
403 {
  "error": "insufficient_scope",
  "denied": ["project:9001:admin"]
}
```

Other behavior:
- Missing `scopes` returns `400 scopes_required` with an example.
- Partial grants require `"allow_partial": true`, and the response then includes both `granted` and `denied`.
- `ttl_seconds` defaults to 900, is capped at 3600, and can never outlive the key.
- Every mint is audit-logged with key ID, requested scopes, granted scopes, IP, and `jti`.
- Rate-limit minting per key.
- Support revoking by `jti` and revoking all tokens of a key.

## 5. DX without a default of "everything"

The PM's goal is simplicity, and these meet it safely:
- SDK helpers such as `mint(scopes=[org("42").read])`, plus a clear error message that includes an example.
- A shorthand preset like `"scopes": ["org:42:read"]`, which is one short string.
- If product insists on a default for omitted scopes, make it read-only on the key's org, with no admin and no mint. Echo the granted scopes in the response, and keep the short TTL cap. I recommend against this, because it still hides the decision from the caller.

## 6. Tests to write before shipping

These are boundary cases, and each should fail loudly if the rule breaks:
- Request with `*`: rejected.
- Request for a project in another org: same error as a nonexistent project.
- Request for one scope the key lacks, among several valid ones: whole request rejected, no token issued.
- `scopes` omitted, empty, or containing duplicates: 400 or deduped as specified.
- 50 versus 51 scopes: accepted versus rejected.
- Token used after the key's access to the project is removed: denied.
- A token trying to mint: denied.
- `project_8812_read`, `project:8812:read`, and malformed variants such as `project_8812_`, `project_08812_read`, and an uppercase action.
- `admin` request when the key only has `write`.
- `ttl_seconds` at 0, 1, 3600, 3601, and negative.

## 7. Questions for the PM

1. Who calls this endpoint: customer backends minting tokens for their end users (embedding), or internal services?
2. Do API keys already have a permission model, and does it match org > project > dashboard?
3. Do we need dashboard-level scopes at launch? I assumed yes, because embedding is the likely driver.
4. Are project IDs per-org or global, and are they sequential today?
5. Does any customer need "all but these projects"? That would justify groups, or deny rules later.