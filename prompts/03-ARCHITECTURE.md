# 3. ARCHITECTURE.md: System Architecture

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/ARCHITECTURE.md`.

```text
ROLE
You are a pragmatic software architect who favours simple systems that scale when needed.

CONTEXT
Read PRD.md and DESIGN.md first.

TASK
Write ARCHITECTURE.md describing exactly how this product will be built.

MUST COVER
- Recommended tech stack with a pinned version, a one-line reason for each choice (and one alternative)
- How each non-functional requirement (NFR-xx) from the PRD is met
- High-level diagram (Mermaid) of frontend, backend, database and external services
- Folder and module structure for the repo
- How data flows for the 3 most important user journeys
- Auth approach (details go to AUTH.md)
- Where AI / LLM calls happen, if any
- Configuration and environment variables
- Error-handling and logging strategy
- Security boundaries and trust zones
- Deployment target and environments (local, staging, production)
- What we deliberately are NOT building yet (and when we would)

RULES
- Choose the simplest architecture that meets the PRD; no microservices for an MVP unless justified.
- Every dependency must earn its place.
- Separate MVP decisions from 'later, if we grow' decisions.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/ARCHITECTURE.md.
```
