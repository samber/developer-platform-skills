**Short answer: no, this isn't OK.** It breaks three invariants outright, and the 30-day rotation defeats the purpose of ephemeral tokens. The fix is small: you host the sandboxes, so your own orchestrator can do the minting. It's cheap to build.

I didn't ask the usual clarifying questions (peak mint rate, validator topology, revocation latency). Your answers would only change the token format and sizing, not the findings below.

## 1. Invariant audit

| # | Violation in the plan | Why it matters |
|---|---|---|
| 6 | The customer's normal API key is in the sandbox as `BRIGHTWELL_API_KEY`. | The parent credential must stay outside the sandbox. A prompt-injected agent, a bad dependency or a crash dump can read it. That's the one credential the design exists to keep out. |
| 5 | The agent calls `/v1/tokens` itself, so the sandbox holds a mint capability. | A sandbox that can mint can outlive its own teardown. |
| 3 | A 30-day token has no per-run kill switch. | A TTL alone leaves a leaked token alive for 30 days. |
| 1 | The "normal" key mints a token, and nothing says the key is limited to `tokens:mint`. | If the key can mint, the token must not exceed it on either axis. |

The rationalization "30-day token, rotate often" doesn't help. Weekly rotation shortens nothing an attacker has already copied. Per-run minting does.

## 2. Mint contract (`POST /v1/tokens`)

- **Caller:** your orchestrator only. It authenticates with the customer key's grant, and the key never reaches the sandbox.
- **Permission:** `tokens:mint` is an explicit opt-in. Existing customer keys don't get it implicitly.
- **Request:** `run_id`, `grant_id`, `ttl_seconds`, `grants` (permissions × scopes), `labels`, and an `Idempotency-Key` header.
- **Response:** the token (shown once), `token_id`, `expires_at`, and the effective grant echoed back.
- **Errors:**
  - A grant wider than the parent returns 403 `grant_exceeds_parent`, naming the pair.
  - A TTL above the max returns 400 `ttl_exceeds_max`.
  - A revoked run returns 403 `run_revoked`.
  - Never silently narrow the grant or clamp the TTL. The run would fail mid-task with no clue why.
- **Quota:** a mint quota per parent key and per tenant, separate from data-plane limits.
- **Prefix:** a distinct secret-scanning prefix, such as `brightwell_eph_`.

## 3. Grant model

- Two axes:
  - Permission: `read` < `write` < `own`.
  - Scope: a hierarchy of tenant > org > project > resource.
- **Attenuation:** every child entry must be covered by a parent entry on both axes. Write it as a pure function and property-test it.
- **Default:** empty or unknown scope means no access.
- **Open item:** decide what `all` means, a snapshot at mint time or live, and document it.

## 4. Run lifecycle

1. Your orchestrator, outside the sandbox, mints at sandbox start with `run_id` bound in the claims.
2. **TTL:**
   - Use the median run plus a margin. Your runs are about 10 minutes typically and 2 hours at worst.
   - Mint 15-minute tokens.
   - Re-mint from the orchestrator at about two thirds of TTL, with jitter. A 2-hour run then needs roughly 12 tokens.
   - The sandbox holds no refresh capability.
3. **Injection:**
   - **Best:** a host egress proxy adds the `Authorization` header to calls to your API. The token never enters the sandbox. You host the sandboxes, so this is feasible.
   - **Fallback:** a mounted tmpfs file (mode 0400) or a local metadata endpoint.
   - **Never:** an env var, a command-line argument or an image layer.
   - **Proxy rule:** look up each sandbox's token by its socket or network namespace, never by a header, so one sandbox can't borrow another's token.
4. **Teardown:**
   - **Proxy-only token:** drop it from the proxy. No kill-switch record is needed.
   - **Token readable inside the sandbox:** write `POST /v1/runs/{run_id}/revoke`, because the agent may have copied it. Stop re-minting first.
   - **Always:** garbage-collect derived state by `run_id`.
5. **Per-run budget:** request count, writes and resources created, enforced at the gateway on `run_id`.
6. **Audit:** log `token_id`, `run_id`, parent chain and labels on every request.

## 5. Parallel sandboxes (50 at once)

Don't share one token. Each sandbox gets its own token with its own `run_id`.

- With a shared token, one leak exposes all 50 runs. Revoking it kills all 50.
- A per-run budget can't tell the runs apart.
- Audit can't answer "which sandbox did this".

To keep it simple operationally, give the 50 tokens one shared `grant_id`. That gives you a job-level kill switch (`POST /v1/grants/{grant_id}/revoke`) and keeps a per-run kill switch too. Fifty mints at start is trivial load.

## 6. Format and expiry

- **Format:**
  - At your likely rate (under about 1k mints/s, one gateway tier), opaque tokens in a store are fine.
  - Store a hash of the token, never the token.
  - If you have several regions or edge validators, use signed tokens with generation revocation instead.
- **Expiry:** validators must check `exp` on every request. Store TTL deletion is garbage collection only. Don't build a timer or cron job per token.
- **Revocation records:** `{key, not_before}`, with `not_before` set to now plus a clock leeway of about 30 s. Drop each record once no token it could match is still accepted (max TTL plus leeway). Publish your revocation latency as a number.

## 7. Gates and metrics

Gates, all must pass:

- A property test shows no child grant exceeds its parent. Mint returns 403 for every widening case.
- An expired token is rejected while its store row still exists.
- A run kill switch rejects that run's tokens within the published latency, and a re-mint for that run is refused.
- A canary token with the real prefix, placed in env, logs and a crash dump, is caught. With the proxy, the token is absent from the sandbox filesystem and environment.
- The same idempotency key and body return the same token.

Metrics:

- Mint rate and denials per parent.
- Attenuation rejects.
- Expired-token rejects.
- Revocation propagation lag.
- Re-mint loop alert: fire when tokens per run exceed 2 + 1.5 × (1 + elapsed time / (2/3 × TTL)). A fixed "tokens per hour" threshold would fire on every healthy 2-hour run.

## Summary of changes

1. Remove `BRIGHTWELL_API_KEY` from the sandbox. The customer key stays with your orchestrator.
2. Move minting to the orchestrator. The agent never calls `/v1/tokens`.
3. Replace the 30-day token with 15-minute tokens re-minted at about two thirds of TTL. Rotate weekly becomes re-mint every ~10 minutes, with no rotation job.
4. Mint one token per sandbox, with a shared `grant_id` per job.
5. Deliver the token through an egress proxy, or a mounted file as fallback. Never an env var.
6. Add run and grant kill switches, `exp` checks on every request, and a per-run budget.

**Cost of the simple plan:** the same-token shortcut saves you one mint call per sandbox. The price is a 30-day, all-50-runs blast radius from a single leak.