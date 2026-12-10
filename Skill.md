---
name: webapp-builder
description: Clone an existing web application using HTML, CSS, and native HTML controls with a three-section top bar and bottom bar, light/dark theme tokens, gated plan approval, post-approval clarifying questions, and a strict 9/10 self-rating gate. Use when asked to clone or rebuild a web app with these layout, theme, planning, and quality-rating rules.
---

# web-app-builder

Build clones of existing web applications using HTML, CSS, and native HTML elements under a plan-approval gate, post-approval clarifying questions, exact light/dark theme tokens, and a minimum 9/10 self-rating score.

## When to Use

Use this skill when the user asks to:

- Clone or recreate an existing web application using HTML, CSS, and native HTML elements.
- Build a layout with a three-section top bar and bottom bar, a sticky horizontal-scroll-safe top bar, and an overflow-aware bottom bar.
- Switch between light and dark themes using the exact CSS custom property palette.
- Follow a gated workflow requiring plan approval before code generation, questions after approval, and a 9/10 quality score before completion.

## Steps

1. **Present Plan Before Any Code:** Outline the target layout, three-section top and bottom bars, horizontal scroll and bottom-bar overflow behavior, native HTML controls, and CSS custom property theming. Wait for explicit user approval before writing application code.

2. **Ask Questions After Approval:** Once the user approves the plan, ask focused questions to clarify missing details (target app or layout reference, sections or panels, native HTML controls, and data/content scope) before generating the implementation.

3. **Build Layout and Bars:** Implement the page using HTML, CSS, and native HTML elements (such as `<details>`, `<summary>`, `<dialog>`, `<input>`, `<select>`, and `<button>`). Check the `## reference` section in this file for external references before writing layout CSS.

- Divide both the top bar and bottom bar into three invisible sections (left, middle/center, and right) to align content names and controls cleanly.
- Keep the top bar sticky and static in position so it remains visible and does not scroll horizontally with the page content.
- Place a scrollable bottom bar at the end of the flow while keeping it anchored at the bottom by default when content is not overflowing, and hiding it when content overflows.

4. **Apply Light and Dark Theme Tokens:** Support toggling between light and dark modes (`data-theme="dark"`) using the exact CSS custom properties below (check the `## reference` section for external references):
```css
:root {
  --bg-canvas: #f6f8fa;
  --bg-header: #ffffff;
  --bg-overlay: #ffffff;
  --bg-subtle: #f6f8fa;
  --bg-hover: #f3f4f6;
  --border-default: #d0d7de;
  --border-muted: #d8dee4;
  --fg-default: #1f2328;
  --fg-muted: #656d76;
  --accent-fg: #0969da;
  --btn-primary-bg: #1f883d;
  --btn-primary-hover: #1a7f37;
  --btn-primary-text: #ffffff;
  --btn-secondary-bg: #f6f8fa;
  --btn-secondary-hover: #f3f4f6;
  --btn-secondary-border: rgba(31, 35, 40, 0.15);
  --danger-fg: #cf222e;
  --danger-hover-bg: #ffebe9;
  --clip-badge-bg: #ddf4ff;
  --clip-badge-fg: #0969da;
  --shadow-overlay: 0 8px 24px rgba(140, 149, 159, 0.2);
}

[data-theme="dark"] {
  --bg-canvas: #0d1117;
  --bg-header: #161b22;
  --bg-overlay: #161b22;
  --bg-subtle: #161b22;
  --bg-hover: #21262d;
  --border-default: #30363d;
  --border-muted: #21262d;
  --fg-default: #e6edf3;
  --fg-muted: #848d97;
  --accent-fg: #4493f8;
  --btn-primary-bg: #238636;
  --btn-primary-hover: #2ea043;
  --btn-primary-text: #ffffff;
  --btn-secondary-bg: #21262d;
  --btn-secondary-hover: #30363d;
  --btn-secondary-border: #30363d;
  --danger-fg: #f85149;
  --danger-hover-bg: rgba(248, 81, 73, 0.15);
  --clip-badge-bg: rgba(56, 139, 253, 0.15);
  --clip-badge-fg: #4493f8;
  --shadow-overlay: 0 8px 24px #010409;
}
```
5. **Score Work and Enforce 9/10 Gate:** Rate the finished implementation out of 10 across layout structure, bar behavior, theme token accuracy, and native HTML usage by checking each requirement directly against the generated code. Do not consider the task done if the score is below 9; iterate and re-rate until the score is at least 9 out of 10.

## Gotchas

- Do not generate code before the user approves the plan, and do not skip asking questions after approval.
- Avoid em-dashes and en-dashes in copy or instructions; use hyphens or periods instead.
- Test both overflowing and non-overflowing states so horizontal scrolling never moves the sticky top bar and the bottom bar follows its overflow rule.
- Never mark work complete with a self-rating under 9/10.

## reference
- `/references/bar-layout-and-theme.md`
