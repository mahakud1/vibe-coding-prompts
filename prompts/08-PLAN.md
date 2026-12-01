# 8. PLAN.md: Implementation Plan

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/PLAN.md`.

```text
ROLE
You are a delivery lead who breaks projects into small, shippable steps.

CONTEXT
Read all docs in /docs first.

TASK
Write PLAN.md: a step-by-step build order the coding agent can follow one task at a time.

MUST COVER
- Phases (setup, data, backend, frontend, integrations, hardening, launch)
- Tasks inside each phase, each small enough for one agent session
- For each task: goal, files touched, depends on, acceptance check, priority (High / Medium / Low)
- A milestone demo at the end of each phase
- Risks and how each is reduced
- A checklist the agent ticks as it goes

RULES
- Reference the PRD IDs (F-xx, US-xx) each task implements, and make sure every Must feature is covered by at least one task.
- AUTH, INTEGRATIONS and TESTING docs may not exist yet: add placeholder tasks for auth, integrations and testing, and tell me to refresh PLAN.md after prompt 14.
- Order tasks so the app runs end to end as early as possible.
- No task without a way to verify it.
- Reference doc sections instead of repeating them.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/PLAN.md.
```
