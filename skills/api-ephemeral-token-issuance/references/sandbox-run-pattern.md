# Sandbox run pattern

Contents: actors, lifecycle, TTL sizing, injection and leak paths, long runs, per-run budgets, teardown, audit.

## Actors

- **Orchestrator** - trusted, outside the sandbox. Holds the parent credential, mints, re-mints, revokes.
- **Sandbox** - untrusted: runs agent code, tool calls, model output, third-party packages. Holds one child token and nothing that mints.
- **Validators** - your API gateways and services. See `run_id` on every request.

## Lifecycle

```
orchestrator + host egress proxy        platform                  sandbox
  | POST /v1/tokens (run_id, grant)  |                                |
  |--------------------------------->|                                |
  |<-------- token, expires_at ------|                                |
  | load token into the proxy only   |         start sandbox -------->|
  |                                  |<-- API call via proxy, proxy --|
  |                                  |    adds Authorization header   |
  | at ~2/3 TTL + jitter: re-mint,   |                                |
  | swap the token inside the proxy  |                                |
  | run ends: stop re-minting, drop  |                                |
  | the token from the proxy         |                                |
  | revoke only if the token was     |                                |
  | readable inside the sandbox      |                                |
  | GC derived state by run_id       |                                |
```

Without a proxy, the token reaches the sandbox through a metadata endpoint or a mounted file, and teardown writes the run kill switch (see Teardown).

## TTL sizing

- Base: p99 run duration plus a grace margin (for example 20%).
- Runs with a long tail: base TTL on the median and re-mint, rather than one TTL covering the slowest run.
- Cap by platform max TTL and by the parent's remaining lifetime.
- Floor well above the clock-skew budget, so skew never rejects a fresh token.

## Injection and leak paths

Ranked by exposure surface, widest first, so move down this list:

- environment variable > command-line argument > image layer > mounted file > local metadata endpoint > host egress proxy

- Environment variables leak through crash reporters, `/proc/<pid>/environ`, child processes, and agents that print their environment while debugging.
- Command-line arguments show in process listings and shell history.
- Image layers persist after the run and get pushed to registries.
- A mounted file (tmpfs, mode 0400, owned by the agent user) dies with the sandbox.
- A local metadata endpoint, reachable only inside the sandbox, lets the orchestrator swap tokens on re-mint with no file write; block it from forwarded network paths so a server-side request forgery cannot reach it.
- A host egress proxy adds the `Authorization` header to the sandbox's outbound calls to your API, so the token never enters the sandbox at all. Agent code can still make calls through the proxy while the run lives, but cannot copy the token out. Restrict the proxy to your API's hostnames. Give each sandbox its own socket or network namespace and look its token up by that connection identity, never by a header or other request field, or one sandbox can borrow another's token and budget. The sandbox talks plain HTTP to the proxy over a host-local socket, and the proxy originates TLS to your API; never install a man-in-the-middle CA inside the sandbox, which would let agent code intercept its other TLS traffic.

Everything readable inside the sandbox is readable by agent code, including a prompt-injected agent. Of the rungs above, only the egress proxy keeps the token itself out of reach.

Redaction:

- Log scrubbers match the token prefix and replace the body.
- Model transcripts and tool outputs are logs too; scrub them before storage.
- Canary test: put a fake token with the real prefix into env, stdout and a crash dump; every sink must redact it.

## Long runs

- Re-mint from the orchestrator, never from inside the sandbox.
- Re-mint at about two thirds of TTL with random jitter, and accept both tokens until the old one expires.
- A healthy run uses about `1 + D / (2/3 x TTL)` tokens, where `D` is the elapsed run time. Alert when a run exceeds `2 + 1.5 x` that; the floor absorbs one retry and one re-mint after a key rotation. A fixed per-hour threshold fires on every healthy long run.

## Per-run budgets

Key a budget on `run_id`, enforced at the gateway:

- Request count and rate.
- Write count, or spend for metered resources.
- Resources created (so a runaway agent cannot create 50,000 objects in 10 minutes).

When the budget trips, fail the run's requests with a named error and notify the orchestrator, which decides whether to revoke.

## Teardown

1. Decide whether the run needs a kill-switch record:
   - Token held only by the egress proxy: no record. Stopping the proxy for this run disables it.
   - Token bound (DPoP-style) to a non-exportable key, or a key held by a sidecar outside agent code's reach, and validators reject proofs signed ahead of time (short proof window plus server nonce or replay check): no record. Destroying the key disables it. Without that proof check, go to the next bullet.
   - Token, or a software proof key, readable by agent code, or a key agent code can make sign on request (vTPM, sidecar) without server nonces or a proof replay check: write the record (`POST /v1/runs/{run_id}/revoke`), because the agent may already have copied both. Stop re-minting first, then give it a lifetime of the run's latest `exp` plus the clock leeway; when a re-mint may still be in flight, use the max TTL.
   - Skip the record only when the run's latest `exp` is closer than the revocation latency.
2. Destroy the sandbox, its mount and any key it held.
3. Garbage-collect derived state keyed by `run_id`: sessions, locks and leases, temp buckets, presigned URLs it minted, webhook subscriptions it created.
4. Close the audit record with outcome and token count.

A sandbox killed without teardown (host crash) still ends safely: the token expires on `exp`, and a sweeper reclaims derived state whose `run_id` has no live token.

## Audit

Every request log line carries `token_id`, `run_id`, `parent_id`, the ancestor chain, labels and tenant. One query by `run_id` reconstructs a run; one matching a credential anywhere in the chain reconstructs a compromise.
