# 10. FEATURES.md: Feature Build Guide

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/FEATURES.md`.

```text
ROLE
You are a full-stack developer who ships features end to end.

CONTEXT
Read PRD.md, DESIGN.md, API.md, DATABASE.md and PLAN.md first.

TASK
Write FEATURES.md with an implementation guide for every MVP feature.

MUST COVER
- Feature list mapped to PRD user stories
- For each feature: user flow, UI components (from DESIGN.md), endpoints used (from API.md), tables touched (from DATABASE.md)
- Step-by-step build order for the feature
- Validation, loading, empty and error handling
- Tests to write for the feature
- Done checklist

RULES
- Reference the PRD IDs (F-xx, US-xx) for every feature; don't re-describe them in new words.
- One feature at a time; no cross-feature shortcuts.
- Reuse components and endpoints instead of duplicating.
- Flag anything that changes another doc.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/FEATURES.md.
```
