# Mint API contract

Contents: request, response, errors, idempotency, caller authentication, companion endpoints.

## Request

```http
POST /v1/tokens
Authorization: Bearer <parent credential>
Idempotency-Key: 6f1c...-run-8812-start
Content-Type: application/json

{
  "run_id": "run_8812",
  "grant_id": "job_311",
  "ttl_seconds": 900,
  "grants": [
    { "permissions": ["read"],  "scopes": ["project:alpha", "project:beta"] },
    { "permissions": ["write"], "scopes": ["project:alpha/dataset:events"] }
  ],
  "pop_jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I",
  "labels": { "agent": "eval-runner", "owner": "team-ml", "purpose": "nightly-eval" }
}
```

- `run_id` is caller-chosen and opaque to you; you bind it, you never trust it for authorization.
- `grant_id` groups the tokens of one job spread over many sandboxes, for a job-level kill switch.
- `grants` is a short list of `permissions x scopes` entries, as defined in SKILL.md step 2. Cap its length.
- `pop_jkt` (optional) is the thumbprint of a public key the token is bound to; the token then carries `cnf.jkt`, and validators require a proof signed by that key on each request. Worth it only when agent code cannot read the private key.
- `labels` are free-form, bounded in count and size, and copied into every audit line.

## Response

```json
{
  "token": "acme_eph_2Hc9...Q7",
  "token_id": "tok_01J...",
  "run_id": "run_8812",
  "expires_at": "2026-12-01T10:15:00Z",
  "grants": ["... effective grant ..."]
}
```

- Return the secret once. A later `GET /v1/tokens/{token_id}` returns metadata only.
- Echo the effective grant so callers can assert it equals the request.

## Errors

| Case                                                  | Status | Error code                                |
| ----------------------------------------------------- | ------ | ----------------------------------------- |
| Parent credential invalid or expired                  | 401    | `invalid_credential`                      |
| Parent lacks `tokens:mint`                            | 403    | `mint_not_permitted`                      |
| Requested grant exceeds parent                        | 403    | `grant_exceeds_parent`, naming the pair   |
| Unknown verb, resource type or empty scope            | 400    | `invalid_grant`                           |
| TTL above platform max or parent's remaining lifetime | 400    | `ttl_exceeds_max`, stating the max        |
| Run or grant already revoked                          | 403    | `run_revoked`                             |
| Mint quota exceeded                                   | 429    | `mint_quota_exceeded`, with `Retry-After` |
| Idempotency key reused with a different body          | 422    | `idempotency_key_mismatch`                |

A TTL clamped silently fails the same way a silently narrowed grant does: the run dies mid-task. Error envelope and wording rules: `samber/developer-platform-skills@api-error-design`.

## Idempotency

Three ways, by rung:

- **Opaque tokens**: the store row is the record. Insert with a conditional write on `(parent_id, idempotency_key)` so concurrent retries cannot both succeed. The row holds the token hash, so a replay cannot rebuild the token from it. Pick one:
  - Keep the full response encrypted for minutes beside the row, return it on replay, then delete it.
  - Return `409` with the original `token_id`; the caller revokes that token and mints under a new key.
- **Signed tokens, record kept**: store the claim set (no secret), a body hash and the signing `kid` under `(parent_id, idempotency_key)`, on the shard that owns that parent. A retry rebuilds the same claims and re-signs.
- **Signed tokens, no record**: derive `token_id` as a keyed hash of `(parent_id, idempotency_key, canonical request body hash)` and floor `iat` to a coarse bucket (for example 10 s). A retry in the same bucket yields an identical token; one crossing the bucket yields a second token with the same `token_id`, so audit and revocation see one identity. A reused key with a different body yields a different `token_id`. This path gives up two things: the `422 idempotency_key_mismatch` check, and quota deduplication - count quota per mint call.

Determinism needs three things:

- A deterministic signature: Ed25519 (RFC 8032) and HMAC are; ECDSA only with RFC 6979 nonces.
- Canonical serialization: fixed claim order, no whitespace variation, one base64 variant.
- A signed (public) format. Encrypted formats with a random nonce, such as PASETO `local`, never repeat.

If the `kid` rotated out of signing between attempts, sign with the retained key or return `409` telling the caller to mint fresh. Keep records for minutes, not days.

## Caller authentication

Ranked by what a leak of the minting credential costs, smallest first:

- `workload identity exchange > short-lived parent token > long-lived API key`

- **Workload identity exchange** - the orchestrator presents an identity token from its own platform (CI OIDC, cloud instance identity) and receives a mint-capable credential with no stored secret. Same pattern as RFC 8693 token exchange.
- **Short-lived parent token** - the orchestrator itself holds a token minted from a long-lived key, refreshed outside any sandbox.
- **Long-lived API key with `tokens:mint`** - simplest; keep it in the orchestrator's secret store, never in a sandbox image.
- **Token minting token** - only when nested delegation is a product requirement. Cap depth (for example 2), require each level to narrow, and carry the whole ancestor chain in the claims so revoking any ancestor kills every descendant. Mint runs full validation on the minting token, revocation list over its own chain included, or a revoked intermediate keeps minting tokens that pass.

## Companion endpoints

- `POST /v1/runs/{run_id}/revoke` - writes the run kill switch; idempotent; returns the `not_before` it wrote.
- `POST /v1/grants/{grant_id}/revoke` - job-level kill switch across sandboxes.
- `POST /v1/tokens/{token_id}/revoke` - for opaque tokens deletes the row; for signed tokens writes a `token_id` record.
- `POST /v1/tokens/introspect` (RFC 7662 shape) - for third parties that cannot validate locally. Rate-limit it; it is a central check by design.
