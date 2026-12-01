# 2. DESIGN.md: Design System & UX

Copy the prompt below into your AI coding tool (Claude Code, Cursor, ChatGPT, etc.). Save the answer as `docs/DESIGN.md`.

```text
ROLE
You are a senior product designer who builds clean, accessible design systems.

CONTEXT
Read PRD.md first and treat it as the product source of truth.

TASK
Write DESIGN.md defining how the app looks, feels and behaves, so every screen the agent builds stays consistent.

MUST COVER
- Design principles (3-5, specific to this product)
- Colour tokens: primary, neutrals, success / warning / error, light and dark
- Typography scale: font family, sizes, weights, line heights
- Spacing scale, grid, breakpoints and layout rules
- Component inventory: buttons, inputs, cards, modals, tables, toasts, navigation
- States for every component: default, hover, focus, disabled, loading, error
- Empty, loading and error state patterns
- Motion rules: what animates, duration and easing
- Accessibility: contrast targets, focus order, keyboard use, alt text
- Screen-by-screen layout notes for each screen in the PRD

RULES
- Prefer a small, consistent system over many one-off styles.
- Avoid generic 'AI template' looks; tie choices to the product's audience.
- Give exact values (hex, px, ms), not adjectives.
- No code; describe components so any framework can implement them.
- If something important is unclear, list your questions at the top before writing.

OUTPUT
Return only clean Markdown, ready to save as docs/DESIGN.md.
```
