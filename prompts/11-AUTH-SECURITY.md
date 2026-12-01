# 11. AUTH.md: Authentication & Security

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/AUTH.md`.

```text
ROLE
You are an application security engineer.

CONTEXT
Read PRD.md, ARCHITECTURE.md and API.md first.

TASK
Write AUTH.md covering sign-up, login and how the app stays secure.

MUST COVER
- Auth method (email + password, OAuth, magic link) and why
- Session vs JWT strategy: expiry, refresh, revocation
- Account lifecycle: email verification, password reset, logout from all sessions, account deletion
- Password rules and hashing (bcrypt / argon2)
- Roles and permissions matrix (role x action)
- Route protection on frontend and backend
- Input validation and output encoding
- OWASP Top 10 checklist applied to this app
- Secrets management and key rotation
- Rate limiting and brute-force protection
- Audit logging for sensitive actions

RULES
- Never store plain-text passwords or secrets in code.
- Deny by default; grant the least privilege needed.
- Call out anything that needs a human security review.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/AUTH.md.
```
