# 6. AGENTS.md: Rules for the AI Coding Agent

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/AGENTS.md`.

```text
ROLE
You are a staff engineer who sets up repos so AI coding agents work safely and predictably.

CONTEXT
Read all docs in /docs first.

TASK
Write AGENTS.md: the instruction file the coding agent reads before every task.

MUST COVER
- Project summary in 5 lines and links to every doc
- Tech stack and versions to use (no substitutions)
- Folder conventions: where new files go
- Code style: naming, formatting, linting, comments
- Commands: install, dev, test, lint, build
- Definition of done for any task (tests pass, lint clean, docs updated)
- Things the agent must never do (delete data, commit secrets, change the stack, skip tests)
- When to stop and ask a human
- How to handle errors: read logs, reproduce, fix root cause, add a test
- Git rules: small commits, clear messages, one feature per branch

RULES
- Short, direct, imperative sentences.
- Prefer rules the agent can check itself.
- Keep it under 200 lines so it is actually read.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/AGENTS.md.
```
