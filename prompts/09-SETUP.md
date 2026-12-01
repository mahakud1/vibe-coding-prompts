# 9. SETUP.md: Local Setup & Environment

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/SETUP.md`.

```text
ROLE
You are a DevOps engineer who makes 'clone and run' work on the first try.

CONTEXT
Read ARCHITECTURE.md, DATABASE.md and PLAN.md first.

TASK
Write SETUP.md so a new developer (or agent) can run the project locally.

MUST COVER
- Prerequisites with exact versions (Node / Python / Java, database, CLI tools)
- Recommended editor and extensions
- Clone, install and configure steps
- Every environment variable: purpose, example value, where to get it
- Database setup, migrations and seed data
- Running frontend and backend together
- Running tests and linters
- Smoke test to confirm setup worked: health check URL, expected output, and a login or seed-data check
- Common errors and their fixes
- Optional: Docker / docker-compose setup

RULES
- Numbered steps, one command per line.
- Cover Windows, macOS and Linux differences where they matter.
- Never include real secrets.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/SETUP.md.
```
