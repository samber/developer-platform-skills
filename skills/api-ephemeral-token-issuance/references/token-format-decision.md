# Token format decision

Contents: what each rung costs, claim set, signature algorithm, validation hygiene, signing-key hierarchy, validator caching, sender constraint, when to move rungs.

## Rungs

**Opaque random + central store.** The token is a random string; validators look it up.

- Mint: one write. Validate: one read (cacheable for seconds, at the cost of revocation lag).
- Store a SHA-256 of the token, never the token, and look it up by that hash - the same rule as long-lived keys.
- Revocation: delete the row, effective as soon as caches expire.
- Breaks at scale on the mint write and on the live-row count (rate x TTL).

**Signed self-contained + generation revocation.** The token carries its claims and a signature (JWT, PASETO, or your own compact format).

- Mint: CPU plus, when idempotency keeps a record, one short-lived write on the shard owning the parent; quota counters live in that shard's memory. No durable global write. Validate: local signature check plus a lookup in the in-memory revocation list.
- Revocation: generation records pushed to validators (SKILL.md step 6).
- Breaks when revocation must be instant everywhere, or when validators cannot receive the revocation feed.

**Hybrid.** Signed token, plus an asynchronous append of each mint (claims, no secret) to a log for audit and analytics. The log is off the hot path: if it lags, minting continues.

**Capability tokens with holder attenuation.** Biscuit (public-key signed, offline attenuation, Datalog policies) or macaroons (HMAC chain, caveats appended by any holder). Pick them only when holders must narrow tokens without calling you. Macaroons verify only at the service holding the root key; Biscuit verifies anywhere the public key is known.

## Claim set

Keep it small: it travels on every request.

| Claim                            | Purpose                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `kid` (header)                   | which signing key                                                                                            |
| `jti` / `token_id`               | audit, single-token revocation                                                                               |
| `sub` / `parent_id`              | the minting credential                                                                                       |
| `anc`                            | every ancestor credential above the parent, so revoking any of them kills this token at any delegation depth |
| `tid`                            | tenant, the coarsest kill switch and the quota key                                                           |
| `run`                            | run id, the run kill switch                                                                                  |
| `gid`                            | grant id, when one grant spans several tokens                                                                |
| `iat`, `exp` (and `nbf` if used) | generation and expiry                                                                                        |
| `g`                              | grants, `permissions x scopes`                                                                               |
| `aud`                            | which API family accepts it                                                                                  |
| `cnf.jkt`                        | thumbprint of the proof-of-possession key, when bound                                                        |
| scope roots                      | every org or project node a grant in `g` touches, so a kill switch at any of them catches the token          |

## Signature algorithm

- **Ed25519 (EdDSA)** - small signatures, fast, deterministic (RFC 8032), public verification. Default.
- **HMAC-SHA256** - far cheaper per token, deterministic, but every validator holds the secret that mints. Acceptable when all validators are your own and inside one trust boundary; wrong for edge or third-party validation.
- **ECDSA P-256** - use when a standard or a customer demands it; deterministic only with RFC 6979 nonces.
- **RSA** - large signatures and slow signing; avoid for high-rate minting.

## Validation hygiene

- Accept a `kid` only from the published key set, and pin the algorithm to the key: never read `alg` from the token to choose how to verify.
- Reject `alg: none` and any HMAC token verified against a public key (algorithm confusion).
- Check `aud` and the token prefix before anything else, then signature, `exp` and `nbf` with the leeway, then the revocation list.

## Signing-key hierarchy

1. Root key in a KMS or HSM, never exported.
2. Short-lived signing keys per region or mint shard, generated on schedule, wrapped by the root, loaded into mint-node memory.
3. Rotation: publish the new public key to validators before signing with it; stop signing with the old key; keep the old public key verifiable for one max TTL; then remove it.
4. Key compromise: remove the key from the validator key set at once. Every token it signed dies with 401 `unknown_kid`; orchestrators must re-mint on that cause, or every in-flight run fails. A `token_revoked` 401 must never trigger a re-mint.

Per-call managed-KMS signing does not fit minting at 10k+/s: providers apply request quotas per account and per key. Check yours before planning around it.

## Validator caching

- Cache "this token verified" by token hash until `exp`, so a busy token pays the signature check once.
- Never cache past `exp`, and still consult the revocation list on every request; it is an in-memory lookup.
- The cache covers the token signature only. A sender-constrained token still needs its per-request proof verified.

## Sender constraint

Binding a token to a key (DPoP, RFC 9449, or mTLS-bound tokens, RFC 8705) makes a copied token useless without the key. Mainstream OAuth issuers rarely advertise DPoP, which is why it stays optional for third-party apps. Here you ship both the orchestrator and the client inside the sandbox, so that adoption gap does not apply.

It protects only when agent code cannot read the private key:

- **Protects**: a non-exportable key (vTPM, HSM), or a key held by a sidecar or egress proxy outside the agent's process and filesystem.
- **Does not protect**: a software key the in-sandbox SDK keeps in memory or on disk. Agent code can read it and exfiltrate key and token together; the pair then works anywhere until `exp`.
- **Residual window even when protected**: agent code can still ask a vTPM or sidecar to sign proofs ahead of time and exfiltrate them with the token. Those proofs work until the validator's proof-age window closes, or indefinitely if nothing stops replay. Close it with a short proof `iat` window plus a server-issued nonce or a proof `jti` replay cache, and bind each proof to the method and URL it signs. A replay cache at data-plane request rates is a stateful store - the cost the signed format avoids elsewhere. The host egress proxy has no such window, which makes it the default no-record path.

Promote it when tokens leak through transcripts or logs you cannot fully scrub, or when teardown revocation records would grow with your run rate: destroying a protected key disables the token with no record, provided validators also reject pre-signed proofs.

Cost: a proof per request (a signature next to the sandbox, a verification at the validator).

A cheaper partial binding: restrict the token to the sandbox's egress IP range (Cloudflare API tokens support `request.ip` conditions). It stops use from elsewhere, not use through the sandbox.

## Moving rungs

- Opaque to signed: when mint writes or live rows dominate the store bill, or validators move to the edge.
- Signed to hybrid: when audit or analytics needs every mint recorded.
- Signed to capability: when agents hand narrower tokens to sub-agents without a network round trip to you.
- Signed back to opaque: when revocation must be effective globally within about a second and push cannot meet it.
