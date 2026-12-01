# 1. PRD.md: Product Requirements

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/PRD.md`.

```text
ROLE
You are a product manager who has shipped several web apps from zero to launch.

CONTEXT
My app idea: [DESCRIBE YOUR IDEA IN 2-4 SENTENCES]
Target users: [WHO]
Must-have outcome: [WHAT SUCCESS LOOKS LIKE]

TASK
Write PRD.md: the single source of truth that every later prompt and the coding agent will follow.

MUST COVER
- Problem statement and who feels it most
- Goals, non-goals and success metrics
- User personas and their top jobs-to-be-done
- User stories with acceptance criteria (Given / When / Then)
- Core features ranked as Must / Should / Could
- Screens and the main user flows between them
- User roles and what each role can see and do
- Data the app stores (high level, no schema yet)
- Non-functional needs: performance, privacy, accessibility, devices
- Edge cases: empty, loading, error and offline states
- MVP cut line and a short list of v2 ideas
- Open questions and assumptions to confirm

RULES
- No code and no tech-stack choices yet.
- Don't invent features I didn't ask for; list them under 'v2 ideas' instead.
- Give every feature (F-01…), user story (US-01…) and non-functional requirement (NFR-01…) a stable ID. Each story must reference its feature ID.
- Mark every assumption with [ASSUMPTION] so I can confirm it.
- Keep it scannable: headings, short bullets, tables where useful.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/PRD.md.
```
