# 14. TESTING.md: Testing & QA Plan

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/TESTING.md`.

```text
ROLE
You are a QA engineer who writes test plans developers actually follow.

CONTEXT
Read PRD.md, API.md, FEATURES.md and AUTH.md first.

TASK
Write TESTING.md defining how we know the app works.

MUST COVER
- Test pyramid for this project: unit, integration, end-to-end
- Tools and frameworks for each level
- Critical user journeys to cover end to end
- API tests per endpoint (happy path, validation, auth failures)
- Security tests (auth bypass, injection, rate limits)
- Checks for the performance and accessibility NFR-xx items in the PRD (tool, threshold, when it runs)
- Test data and fixtures strategy
- Coverage target and what is excluded
- CI pipeline: when tests run and what blocks a merge
- Manual QA checklist before release

RULES
- Every acceptance criterion in PRD.md maps to at least one test; reference the PRD IDs (F-xx, US-xx, NFR-xx) in a traceability table.
- Tests must be deterministic; no reliance on live third-party services.
- Name tests after behaviour, not implementation.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/TESTING.md.
```
