# Lab 10: Design to Code with the Figma MCP server

**Figma file:** https://www.figma.com/design/dxtfOehu31KHxkFo9rBUia
**Product:** "Qadam", a landing page for a habit-tracker app (1280 px desktop frame)

| Figma page | What it contains |
|---|---|
| `1 – Before (messy)` | v1: the same landing page built the "wrong" way (frame `Frame`, 37 loose layers, 20 called `Rectangle`, hard-coded hex colours, no Auto Layout, no components) |
| `Components` | `Button` (component set, **Style** = Primary / Secondary / Inverse × **Size** = Medium / Large = 6 variants, text property `Label`), `FeatureCard`, `HabitRow`, `NavLink` |
| `2 – After (clean)` | v2: the landing page assembled only from component instances, with nested Auto Layout and named layers (`Header`, `Hero`, `HeroContent`, `FeatureGrid`, `CTABanner` …) |
| `3 – Code → Figma (bonus)` | the v2 HTML sent back into Figma as editable layers |

**Design system (v2)**
- Variable collection `Qadam Tokens` (21 variables). Each one has a scope and WEB code syntax `var(--…)`:
  - colour: `color/brand/primary|strong`, `color/bg/page|subtle|card|accent|icon`, `color/text/primary|secondary|muted|on-brand`
  - spacing: `space/xs 8 · sm 16 · md 24 · lg 32 · xl 48 · 2xl 80`
  - radius: `radius/sm 8 · md 12 · lg 16 · xl 24`
- Text styles: `Display/H1`, `Heading/H2`, `Heading/H3`, `Heading/CTA`, `Body/Large`, `Body/Default`, `Label/Large`, `Label/Default`, `Brand/Logo` (Inter)
- Every fill, padding, gap and radius in the components and the page is bound to a variable.

## Repository layout

```
lab10/
  .vscode/mcp.json        remote Figma MCP server config for VS Code
  v1/index.html           code generated from the messy design (node 1:2)
  v2/index.html           code generated from the clean design (node 2:56)
  screenshots/            design-v1, code-v1-desktop/mobile, design-v2, code-v2-desktop/mobile, code-to-figma-v2
```

To view the pages, run `python -m http.server 8765` inside `lab10/`, then open `http://localhost:8765/v1/` or `/v2/`.

## 1. MCP setup

1. In VS Code, run `MCP: Add Server…` → HTTP → `https://mcp.figma.com/mcp`. This writes [.vscode/mcp.json](.vscode/mcp.json).
2. Run `MCP: List Servers` → `figma` → **Start Server**, then sign in to Figma in the browser and allow access.
3. The Output panel (`MCP: figma`) shows `Connection state: Running`, then the OAuth discovery, then `Discovered 52 tools`:

   ![VS Code: Figma MCP server running, 52 tools discovered](screenshots/vscode-mcp-running.webp)

4. In Copilot Chat (Agent mode), type `#get_design_context`. The Figma tools (`get_design_context`, `get_screenshot`, `get_metadata`, `get_variable_defs`, `use_figma` …) appear in the list. If they don't, restart VS Code. In our setup, typing `#get_design_context` in the VS Code chat (Agent mode) inserted the Figma tool as a tool chip:

   ![VS Code chat: #get_design_context resolved to the Figma MCP tool](screenshots/vscode-get-design-context.png)

> Note: the generation in this repo was done with an AI coding agent (Claude Code) connected to the **same remote server** `https://mcp.figma.com/mcp`, signed in with the student Figma account. The tools and prompts are identical to the VS Code + Copilot setup.

## 2. Prompts used (in order)

| # | Prompt | MCP tool(s) called |
|---|---|---|
| P1 | "Create a new Figma design file *Lab10 – Design to Code* in my team." | `whoami`, `create_new_file` |
| P2 | "Draw a landing page for a habit-tracker app *Qadam*: nav, hero with 2 buttons and a preview of 3 habits, 3 feature cards, CTA banner. Place everything with absolute coordinates and leave default layer names." | `use_figma` |
| P3 | "Generate HTML/CSS for this frame: https://www.figma.com/design/dxtfOehu31KHxkFo9rBUia?node-id=1-2" | `get_design_context` → `v1/index.html` |
| P4 | "Fix the design: create colour/spacing/radius variables and text styles, make Button (Style×Size), FeatureCard, HabitRow and NavLink components, and rebuild the page from instances with Auto Layout and meaningful layer names." | `use_figma` ×4 |
| P5 | "Generate HTML/CSS for this frame. Use the Figma variables as CSS custom properties, map components to reusable classes, use semantic HTML, and make it responsive down to 390 px: https://www.figma.com/design/dxtfOehu31KHxkFo9rBUia?node-id=2-56" | `get_design_context` → `v2/index.html` |
| P6 | "Send `v2/index.html` back to Figma as editable layers." | `html_to_figma` |

## 3. Before and after screenshots

| | Figma design | Generated code (1280 px) | Generated code (390 px) |
|---|---|---|---|
| **v1** | ![](screenshots/design-v1.png) | ![](screenshots/code-v1-desktop.png) | ![](screenshots/code-v1-mobile.png) |
| **v2** | ![](screenshots/design-v2.png) | ![](screenshots/code-v2-desktop.png) | ![](screenshots/code-v2-mobile.png) |

## 4. Table of differences

### 4.1 Design vs generated code

| Aspect | v1 (messy design → code) | v2 (clean design → code) |
|---|---|---|
| **Spacing / layout** | Pixel-perfect at exactly 1280 px, but only because every element is `position:absolute` with `left/top`. Changing any text breaks the layout. | Matches the design. Spacing comes from Auto Layout and becomes `display:flex` + `gap`/`padding` with `var(--space-*)`. |
| **Colours** | 12 raw hex values, including two "almost duplicates" carried into the code: `#4b5563` vs `#4a5562` (nav text), `#4f46e5` vs `#4e46e4` (button text). | 11 colour tokens. Code uses `var(--color-text-secondary)` etc., so there are no duplicates. |
| **Fonts** | Size and weight correct, but `line-height: normal`. Subtitle line spacing is tighter than intended. | Line height comes from text styles (1.15 / 1.5 / 1.2), so the code matches the design. |
| **Buttons** | Each button is a `div` rectangle with a `p` placed over it. They aren't clickable or focusable, and the label is offset by hand (not centred). | `Button` becomes `.btn .btn--primary/secondary/inverse .btn--large`, rendered as real `<a>`/`<button>` with centred labels and a focus ring. |
| **Habit rows** | Streak sits right after the name (text was positioned by hand). | `HabitRow` uses `space-between`, so the streak is aligned right. |
| **Structure / semantics** | 37 sibling nodes and no hierarchy. The agent has no way to tell that "Rectangle" + "Get started" form a button. | Layer names become semantic tags: `Header` → `<header>`, `Nav` → `<nav>`, `FeatureCard` → `<article>`, the habit preview → `<ul>`. |
| **Responsiveness** | None. The page is fixed at 1280 px, and at 390 px you only see the left part with horizontal scroll. | The hero, feature grid and CTA stack into one column at ≤ 900 px. Nav links hide; padding shrinks to `space/sm`. |
| **Reuse** | 0 components. A change to one card has to be copied by hand into all 3. | 4 components become CSS classes. Changing a token or a class changes every instance. |
| **Remaining v2 mismatches** | – | Emoji glyphs render differently (Windows emoji vs Figma). The responsive layout is the agent's own decision, because the Figma file has only a desktop frame. |

### 4.2 v1 code vs v2 code

| Metric | v1 | v2 |
|---|---|---|
| Absolutely positioned elements | 37 | 0 |
| Distinct hard-coded colour values | 12 (incl. 2 near-duplicates) | 0 outside `:root` |
| Semantic elements (`header/nav/main/section/article/h1-h3/button/a/ul`) | 0 | 24 |
| Interactive, keyboard-focusable controls | 0 | 8 |
| Works at 390 px without horizontal scroll | no | yes |

## 5. Bonus: Code → Figma

`v2/index.html` was sent back with `html_to_figma` (page `3 – Code → Figma (bonus)`):

![](screenshots/code-to-figma-v2.png)

- **Good:** 69 layers, of which 42 are Auto Layout frames. Layer names come from the HTML semantics (`Header`, `Navigation - Main`, `Heading 1`, `List - Example habits`, `List Item`), and the visual result is close to the page.
- **Not clean:** 0 component instances. Buttons, cards and rows come back as plain frames, so the variants and the `Label` property are lost. Many layers have generic names (`Container`, `Section`, `Text`, `Button`). The hero preview card came out narrower (~290 px instead of 400 px) and the habit rows hug their text ("Read 20 pages🔥 5" is cramped). The flexbox sizing (`flex: 0 0 400px`) did not survive the import.
- **Conclusion:** code → Figma is a good starting point for a screenshot-accurate layout, but turning it back into a real design system (components and variants) is still manual work.

## 6. Conclusions: what helps the AI and what gets in its way

**Helps**
1. **Auto Layout.** It turns directly into flex/gap/padding, so the code survives content changes and can be made responsive.
2. **Variables with code syntax.** The MCP output already contains `var(--color-brand-primary, #4f46e5)`, so the agent reuses tokens instead of inventing hex values.
3. **Components with variants and properties.** The MCP output contains a typed component (`Button({style, size, label})`) plus its description. The agent writes one class per variant instead of copying markup.
4. **Meaningful layer names.** `Header`, `Nav` and `FeatureCard` tell the agent which HTML element to use and what the element means.
5. **Text styles.** They supply the exact line height and weight. Without them the agent falls back to `line-height: normal`.

**Gets in the way**
1. **Absolute positioning.** The code is "correct" at one width only, and buttons become a rectangle plus loose text.
2. **Hard-coded, almost identical colours.** The agent faithfully copies the design's mistakes (`#4a5562` next to `#4b5563`).
3. **Default names (`Frame`, `Rectangle`).** Without them the agent can't tell a button from a background, which leads to non-semantic, inaccessible HTML.
4. **No mobile frame.** Even with a clean design, the agent has to guess the breakpoints.

**Main takeaway:** generated code can't be better than the design structure it reads. The MCP server passes the file's structure (layout, tokens, components, names) to the agent as it is, and the pixels alone don't carry it. When we fixed the design (v2), the same prompt produced tokenised, semantic and responsive code.
