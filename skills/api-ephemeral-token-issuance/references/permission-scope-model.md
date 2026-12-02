# Permission x scope model

Contents: the two axes, encoding, the attenuation check, `all` semantics, large scope sets, scope explosion, worked examples.

## The two axes

- **Permission** answers "what may it do": an ordered verb set. A typical ladder: `read` < `write` < `own`. `own` adds delete, share and changing permissions. Keep the ladder short; product-specific verbs (`execute`, `approve`) sit beside it, not inside it.
- **Scope** answers "on what": resource identifiers on a hierarchy, for example `tenant:t1 > org:o1 > project:alpha > dataset:events`. A grant on a node covers its descendants.

A grant entry is `permissions x scopes`: every listed verb on every listed resource. A token carries a short list of entries when one product does not fit, for example read on two projects and write on one dataset.

Why two axes: N verbs and M resources give N x M flat strings but N + M entries in a product. Product APIs that grow resources faster than verbs (projects, repos, buckets) hit token-size limits with flat strings first.

## Encoding

```json
"grants": [
  { "p": ["read"],  "s": ["project:alpha", "project:beta"] },
  { "p": ["write"], "s": ["project:alpha/dataset:events"] }
]
```

- Short keys (`p`, `s`) save bytes in signed tokens sent on every request.
- Resource paths, not bare IDs, so the covering check is a prefix test on path segments (match whole segments: `project:alpha` must not cover `project:alphabet`).
- Cap entries per token (for example 10) and IDs per entry (for example 50). Above the cap, use a scope-set reference (below).

## Attenuation check

Child grant `C` is allowed under parent grant `P` when for every entry `c` in `C` and every verb `v` in `c.p` and every scope `r` in `c.s`, some entry `q` in `P` has a verb implying `v` and a scope that is `r` or an ancestor of `r`.

```
// ✓ Good - parent: own on project:alpha; child: write on project:alpha/dataset:events
// ✓ Good - parent: read on all; child: read on project:beta
// ✗ Bad  - parent: read on project:alpha; child: write on project:alpha   (verb widened)
// ✗ Bad  - parent: write on project:alpha, project:beta; child: read on all (scope widened)
// ✗ Bad  - parent: write on project:alpha; child: grants: []              (empty is invalid, not "inherit")
```

- Implement once, as a pure function shared by mint and by any offline-attenuation verifier.
- Property-test it: generate random parent grants and random children, assert the function never returns true when a concrete (verb, resource) pair is reachable by the child and not by the parent.
- The parent's own grant is evaluated at mint time. When the parent later loses access, its children keep the old grant until they expire unless the parent's kill switch fires. Wire permission downgrades of a parent to bump its revocation record when the lag matters.

## `all` semantics

Pick one, document it, and test it:

- **Live** - `all` covers resources created after mint. Fine for minutes-long tokens; the reader of the API reference must know it.
- **Snapshot** - `all` expands at mint to the resources that exist then. Safer for long tokens, costs a scope-set reference when the tenant is large.

`all` is always bounded by the tenant (or org) of the parent. A parent with a list cannot mint `all`, and a child of an `all` parent asking for `all` gets the parent's semantics, never wider.

## Large scope sets

- Up to the cap, embed IDs.
- Above it, create a server-side scope set (`scopeset:ss_91@v3`) at mint and reference it. Validators cache scope sets by ID and version; the set is immutable, so the cache never needs invalidation, only expiry with the token.
- Never put thousands of IDs in a header: proxies and gateways reject oversized headers before your validator runs.

## Avoiding scope explosion

- Grow resources on the scope axis and keep verbs few.
- Group resources the customer already groups (projects, environments) instead of inventing token-only groupings.
- Reuse the product's existing role vocabulary when one exists; a token grant then reads as "role X on resource Y" and maps to the same enforcement code. Scope naming for OAuth apps lives in `samber/developer-platform-skills@oauth2-provider-design`.
