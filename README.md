# Vibe Coding Prompts

15 copy-paste prompts that turn an app idea into a planned, documented and testable project **before** your AI coding agent writes a line of code.

Each prompt produces one Markdown file in `docs/`. Later prompts read the earlier files, so the agent always builds from the same source of truth instead of guessing.

## How to use

1. Create an empty project folder with a `docs/` directory.
2. Run the prompts **in order**. Save each answer as the file shown in the table (all in `docs/`, except the root `README.md`).
3. Review and edit every file yourself: you own the decisions, the AI drafts them.
4. Point your coding agent at `docs/AGENTS.md` and `docs/PLAN.md`, then build one task at a time.
5. Use prompt 15 whenever something breaks.

## The 15 prompts

| # | Prompt | Saves as | What it does |
|---|---|---|---|
| 1 | [Product Requirements](prompts/01-PRD.md) | `docs/PRD.md` | Turns your idea into goals, user stories, features and the MVP cut |
| 2 | [Design System & UX](prompts/02-DESIGN.md) | `docs/DESIGN.md` | Colours, type, spacing, components and UX states |
| 3 | [System Architecture](prompts/03-ARCHITECTURE.md) | `docs/ARCHITECTURE.md` | Tech stack, folder structure, data flow and deployment |
| 4 | [Database Design](prompts/04-DATABASE.md) | `docs/DATABASE.md` | Tables, relations, indexes, migrations and seed data |
| 5 | [API Specification](prompts/05-API.md) | `docs/API.md` | Every endpoint with requests, responses and errors |
| 6 | [Rules for the AI Coding Agent](prompts/06-AGENTS.md) | `docs/AGENTS.md` | House rules and guardrails for the AI coding agent |
| 7 | [Project README](prompts/07-README.md) | `README.md` | Overview, quick start and links to every doc |
| 8 | [Implementation Plan](prompts/08-PLAN.md) | `docs/PLAN.md` | Phased, step-by-step build order with checks |
| 9 | [Local Setup & Environment](prompts/09-SETUP.md) | `docs/SETUP.md` | Exact steps to run the project locally |
| 10 | [Feature Build Guide](prompts/10-FEATURES.md) | `docs/FEATURES.md` | End-to-end build guide for each feature |
| 11 | [Authentication & Security](prompts/11-AUTH-SECURITY.md) | `docs/AUTH.md` | Login, JWT / sessions, roles and OWASP checklist |
| 12 | [MCP Connections](prompts/12-MCP.md) | `docs/MCP.md` | Connecting the agent to tools via MCP servers |
| 13 | [Third-party Integrations](prompts/13-INTEGRATIONS.md) | `docs/INTEGRATIONS.md` | Payments, AI APIs, email and cloud storage |
| 14 | [Testing & QA Plan](prompts/14-TESTING.md) | `docs/TESTING.md` | Unit, integration and end-to-end test plan |
| 15 | [Debugging Playbook](prompts/15-DEBUGGING.md) | `docs/DEBUGGING.md` | Systematic process to find and fix bugs |

## Recommended project layout

```text
my-app/
├── docs/
│   ├── PRD.md
│   ├── DESIGN.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── API.md
│   ├── AGENTS.md
│   ├── PLAN.md
│   ├── SETUP.md
│   ├── FEATURES.md
│   ├── AUTH.md
│   ├── MCP.md
│   ├── INTEGRATIONS.md
│   ├── TESTING.md
│   └── DEBUGGING.md
├── src/
├── tests/
├── .env.example
└── README.md        # from prompt 7
```

## Tips

- **Fill the placeholders.** Prompt 1 has `[DESCRIBE YOUR IDEA]`; the more specific you are, the better every later file gets.
- **Keep docs in sync.** When a decision changes, update the doc first, then ask the agent to update the code.
- **Small tasks win.** One PLAN.md task per agent session keeps changes reviewable.
- **Refresh after prompt 15.** Re-run prompts 7 (README) and 8 (PLAN) once all docs exist, so they cover auth, integrations and testing.
- **Answer the questions.** Each prompt asks the AI to list open questions; answer them before moving on.

## License

Licensed under [CC BY 4.0](LICENSE). Use, remix and share freely, with credit to **Srinivas Mahakud**.

---

Made by **Srinivas Mahakud**. If this helped, star the repo and subscribe for more AI engineering, explained simply.
