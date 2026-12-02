Not OK as written. Fix four things before shipping.

**Verdict: 4 problems, ranked.**

1. 🔴 **Customer's normal API key inside the sandbox.**
   - Agents run LLM-driven code. Prompt injection, a malicious dependency, or a logged env dump can leak the key.
   - A normal key is long-lived and broad. Leak = full account compromise, not one job.
   - Env vars also show up in `/proc`, crash dumps, `docker inspect`, and agent transcripts.
   - The `/v1/tokens` call does not help. The key must already be in the sandbox to make it.

2. 🔴 **30-day token for a 10-minute to 2-hour job.**
   - Lifetime is 360x to 4,300x longer than needed. Weekly rotation does not shrink the leak window much.
   - If a leaked token lives 30 days and rotation only runs weekly, revoke it manually or accept up to 30 days of exposure.

3. 🟠 **One shared token across 50 parallel sandboxes.**
   - One compromised sandbox exposes all 50.
   - No per-sandbox audit trail. You cannot tell which agent made a call.
   - You cannot revoke one sandbox without killing the other 49.
   - Rate limits hit all 50 together, so one runaway agent starves the rest.

4. 🟠 **Agent mints its own token.**
   - The agent controls its own scope and lifetime, if the endpoint allows any request.
   - Weekly rotation can also break a 2-hour run that straddles the rotation moment.

**What to change:**

1. **Mint tokens on the platform side, not in the sandbox.**
   - Your orchestrator calls `/v1/tokens` at sandbox start, using the customer's key held server-side.
   - The sandbox receives only the scoped token. The customer's normal key never enters it.
   - Keep the env var name `BRIGHTWELL_API_KEY` if you want SDK compatibility. Its value is now the scoped token.
2. **One token per sandbox.**
   - Cost is one extra API call per sandbox. 50 sandboxes = 50 tokens.
   - Tag each with `sandbox_id` and `job_id`. Audit logs then show which agent did what.
   - Revoke the token when the sandbox stops.
3. **Short TTL, sized to the job.**
   - Default 4 hours. Max 24 hours. Cap the lifetime server-side, since the caller must not be able to raise it.
   - The orchestrator re-mints before expiry for rare longer runs. Drop weekly rotation: it no longer matters.
4. **Scope narrowly.**
   - Limit to the endpoints and CRM objects the job needs. Default read-only. Require explicit opt-in for write and delete.
   - Bind the token to the customer's tenant, and optionally to the sandbox's egress IP range.
5. **Contain blast radius.**
   - Add per-token rate limits, so one agent cannot burn the customer's whole quota.
   - Alert on a token used from outside its sandbox network, and on unusual volume.
   - Redact the token from sandbox logs and transcripts.

**If you must keep the agent calling `/v1/tokens` itself** (e.g. to avoid orchestrator changes), the least-bad variant is:
- Inject a one-use bootstrap credential, not the normal key. It is valid for minutes and works only on `/v1/tokens`.
- The endpoint returns a token capped by server-side policy: tied to `sandbox_id`, TTL at most 4 hours, scope at most the job's.
- This is weaker than platform-side minting, because the agent still triggers issuance. It is still far better than the plan as written.

**Effort:** the platform-side minting change is about 1 to 3 days if your orchestrator already holds customer credentials. Per-sandbox tokens and short TTLs are mostly config on the same endpoint.

**Next:** decide who calls `/v1/tokens`: orchestrator (recommended) or agent with bootstrap credential. Tell me which, and I'll draft the endpoint request and response shape.