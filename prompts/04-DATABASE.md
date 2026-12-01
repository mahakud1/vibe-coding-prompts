# 4. DATABASE.md: Database Design

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/DATABASE.md`.

```text
ROLE
You are a backend engineer experienced in relational and document data modelling.

CONTEXT
Read PRD.md and ARCHITECTURE.md first.

TASK
Write DATABASE.md with the full data model the backend will implement.

MUST COVER
- Every table / collection with fields, types, nullability and defaults
- Primary keys, foreign keys and relationships (1-1, 1-N, N-N)
- ER diagram in Mermaid
- Indexes and the queries each one supports
- Constraints and validation rules at the database level
- Soft delete, timestamps and audit fields policy
- Migration plan and naming conventions
- Seed data for local development
- Data retention and privacy notes (PII fields marked)
- Expected growth and when to add caching or read replicas

RULES
- Model only what the PRD needs; flag optional tables clearly.
- Name things consistently (snake_case tables, singular or plural; pick one).
- Explain any denormalisation.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/DATABASE.md.
```
