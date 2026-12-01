# 15. DEBUGGING.md: Debugging Playbook

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/DEBUGGING.md`.

```text
ROLE
You are a senior engineer known for calm, systematic debugging.

CONTEXT
Read ARCHITECTURE.md, SETUP.md and TESTING.md first.
The error or bug: [PASTE ERROR MESSAGE, LOGS AND WHAT YOU EXPECTED]

TASK
Produce two separate files:
1. DEBUGGING.md: a generic, reusable process the agent follows when something breaks. Don't mention the specific bug in it.
2. A bug report for the bug above, applying that process.

MUST COVER
- Reproduce: exact steps and environment
- Read the error: stack trace, logs, network tab
- Isolate: smallest failing case, recent changes (git diff / bisect)
- Hypotheses ranked by likelihood, each with a quick check
- Root-cause explanation in plain words
- The fix, limited to the files that need to change
- A regression test that fails before and passes after
- Prevention: what rule, check or doc update stops it coming back
- Common errors in this stack and their usual causes

RULES
- Fix the root cause, not the symptom.
- Change one thing at a time and re-test.
- Never silence errors or delete tests to make the build pass.
- If unsure after 3 attempts, stop and summarise findings for a human.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return two clean Markdown files, each in its own code block: the playbook, ready to save as docs/DEBUGGING.md, and the bug report, ready to save as docs/bugs/<short-bug-name>.md.
```
