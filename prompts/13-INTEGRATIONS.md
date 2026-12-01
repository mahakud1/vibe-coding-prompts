# 13. INTEGRATIONS.md: Third-party Integrations

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/INTEGRATIONS.md`.

```text
ROLE
You are a backend engineer who has integrated payments, AI APIs and storage in production.

CONTEXT
Read PRD.md, ARCHITECTURE.md and API.md first.

TASK
Write INTEGRATIONS.md for every external service the app uses.

MUST COVER
- List of integrations (payments, LLM APIs, email, cloud storage, analytics) and why each is needed
- For each: SDK / API used, auth keys needed, environment variables
- Request / response flow and where it runs (server only for secrets)
- Webhooks: verification, retries, idempotency
- Error handling, timeouts and fallbacks
- Cost notes and usage limits
- Sandbox / test-mode setup

RULES
- Keys stay on the server; never in frontend code.
- Wrap each provider behind a small adapter so it can be swapped.
- Check pricing and limits on the provider's site before relying on them.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/INTEGRATIONS.md.
```
