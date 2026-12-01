# 5. API.md: API Specification

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/API.md`.

```text
ROLE
You are an API designer who writes clear, consistent REST contracts.

CONTEXT
Read PRD.md, ARCHITECTURE.md and DATABASE.md first.

TASK
Write API.md specifying every endpoint the frontend and integrations will use.

MUST COVER
- Base URL, versioning and content type
- Authentication header and token handling
- For each endpoint: method, path, purpose, auth required, request body, query params, responses with status codes, example JSON
- Validation rules per field
- Pagination, filtering and sorting conventions
- Standard error format and error codes
- Rate limits per route group
- Idempotency for create and payment endpoints
- Webhooks (incoming and outgoing), if any
- File upload / download rules, if any
- A machine-readable OpenAPI 3 spec (YAML) covering every endpoint, in a separate code block at the end

RULES
- Reference the PRD IDs (F-xx, US-xx) each endpoint serves.
- Stay consistent with DATABASE.md names.
- Use standard REST semantics and HTTP status codes.
- No implementation code; contracts, examples and the OpenAPI spec only.
- Keep the OpenAPI spec identical in content to the Markdown endpoints.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/API.md.
```
