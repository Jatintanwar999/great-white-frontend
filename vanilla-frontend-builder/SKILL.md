---
name: vanilla-frontend-builder
description: Builds production-grade static frontends with semantic HTML5, modern vanilla CSS, and framework-free JavaScript — multi-page sites, landing pages, forms with custom validation, calculators, and DOM widgets. Enforces design tokens, mobile-first responsive layout, WCAG 2.1 AA accessibility, and thin vertical-slice delivery. Use when writing or reviewing HTML, CSS, or JavaScript for a site that ships without React, Vue, Tailwind, Bootstrap, or any build step.
license: MIT
compatibility: Any agent supporting the Agent Skills Open Standard. No build step, package manager, or framework required; outputs plain .html, .css, and .js files served statically.
metadata:
  version: "2.0.0"
  scope: universal
  stack: html5, css3, javascript-es2020
---

# Vanilla Frontend Builder

Write frontends that look designed and behave correctly without a framework. The rules below are the standard, not suggestions — apply them unless the user explicitly overrides one.

## Execution Workflow

### 1. Plan structure and tokens first

Before writing component rules:

- Declare every colour, radius, shadow, spacing, and container width as a `:root` custom property in `style.css`. Component rules reference `var(--token)`; no raw hex or magic pixel appears below `:root`.
- Map semantic landmarks before reaching for `<div>`: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`. A `<div>` is the fallback when nothing semantic fits.
- Keep shared header and footer markup **byte-identical** across every page in a multi-page site, and mark the current page twice: `aria-current="page"` plus `.active` on the link.

### 2. Load the reference that matches the task

| Open | When the task is |
|---|---|
| [`references/design-tokens.md`](references/design-tokens.md) | Styling, layout, tokens, typography, responsive strategy, visual polish, hover/focus states |
| [`references/interactive-patterns.md`](references/interactive-patterns.md) | DOM scripting, event handling, calculators, form validation, mobile nav toggle, state handling |
| [`references/verification-checklist.md`](references/verification-checklist.md) | Debugging a layout or behaviour bug, and the pre-completion gate |

Read one. Read two only when the work genuinely spans them — a validated form needs `interactive-patterns.md` plus the focus rules in `design-tokens.md`.

### 3. Implement in thin vertical slices

Ship one working path at a time — markup, style, behaviour, verified — before starting the next. Never write an entire site in one pass.

**HTML**

- Valid, semantic markup. Exactly one `<h1>` per page; never skip a heading level.
- `alt` describes the image's content and purpose. `alt=""` for decorative images only — never omit the attribute.
- Every form control has an explicit `<label for="...">` bound to its `id`. Placeholder text is not a label.
- Never set fixed `width`/`height` on a content image to force a size; let CSS do it.

**CSS**

- Universal reset, `:root` tokens, then components — in that order.
- Mobile-first: base styles target the smallest viewport, `@media (min-width: ...)` adds capability. Never start from desktop and override downward.
- Flexbox for one-dimensional alignment, CSS Grid for two-dimensional layout. Fluid type with `clamp()`; `100dvh`, never `100vh`.
- Spend boldness in one place. One memorable element per page; everything around it stays quiet.

**JavaScript**

- `<script src="app.js" defer></script>` in `<head>` — never a bare `<script>` in the middle of the document, never an inline handler attribute.
- Cache DOM references at the top of the file. Attach listeners in one block. Keep business logic separate from rendering.
- `id` or `data-*` for JS hooks; `class` for CSS. The two never cross over.

### 4. Verify before finishing

Run [`references/verification-checklist.md`](references/verification-checklist.md). Do not claim the work is done until you have: zero console errors, keyboard traversal of every control, and zero horizontal overflow at `320px`, `768px`, and `1280px`.

## Non-negotiable rules

1. **No frameworks, no build step.** No React, Vue, Svelte, Tailwind, Bootstrap, jQuery, or bundler. Plain files that open in a browser.
2. **No raw values below `:root`.** Hardcoded hex, arbitrary `13px` padding, and one-off shadows are bugs, not shortcuts.
3. **No mutation of `element.style` for state.** Toggle a class. `.is-invalid`, `.is-open`, `.active` — the stylesheet owns appearance.
4. **No `outline: none`.** Replace the default ring with `:focus-visible` — never delete it.
5. **No invisible focus and no colour-only signalling.** Contrast 4.5:1 for body text, 3:1 for large text and UI edges. Red border alone is not an error message.
6. **No `alert()`.** Feedback belongs in the page, in a `role="alert"` container or an inline status banner.
7. **No numeric work on raw string values.** `.value` is a string even on `type="number"`. Trim, check for empty, then convert.
8. **No desktop-first media queries.** `min-width` only. The exception is a genuine desktop-only enhancement, documented as such.
9. **No duplicated component blocks.** When a second near-identical card appears, extract the pattern — do not paste and re-tune.

## Project layout

```
site/
├── index.html  about.html  contact.html
├── css/style.css
├── js/app.js
└── img/
```

Lowercase, hyphenated filenames. Relative paths from each page. One stylesheet, one script per site unless a page genuinely needs its own.

## Rationalisations to reject

| Excuse | Reality |
|---|---|
| "Accessibility is a later pass" | Retrofitting it costs several times more than building it in. |
| "It's only a prototype" | Prototypes become the product. Foundation decisions survive. |
| "The design isn't final, so skip styling" | Unstyled output reads as broken. Start from tokens. |
| "Hardcoding the colour is faster" | One hex in twelve places is twelve edits later. Token it now. |
| "I'll test it all at the end" | A markup bug in slice one makes slices two to five wrong. |

## Limits

This skill covers static frontends. It does not cover server rendering, API design, authentication, build tooling, or TypeScript — say so rather than improvising a framework-shaped solution.

For a first-principles explanation of a concept rather than a rule to apply, `frontend-course-notes` in the same repository is the long-form reference.
