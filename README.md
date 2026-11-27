# Frontend Web Development Skill

A coding standard and reference organized so it's easy to use:

- **SKILL.md** — a short hub: hard rules to follow when writing frontend code, which file to open for each task, and a quick-reference index.
- `references/html.md` — HTML: tags vs elements, attributes, semantics, boilerplate, images, forms, the multi-page site build.
- `references/css.md` — CSS: selectors, reset, box model, flexbox, grid, media queries, hamburger menu, page styling.
- `references/js.md` — JavaScript: variables, DOM, functions, events, data types, validation, two working app builds (tip calculator, form validation).
- `references/timestamps.md` — every chapter with its start time, so you can jump to any moment.

## How to use

Open the reference file that matches your task:

| Task | File |
|---|---|
| Write HTML | references/html.md |
| Write CSS | references/css.md |
| Write JavaScript | references/js.md |
| Find a chapter time | references/timestamps.md |

Only load what you need. The full skill is about 32,000 tokens if you load everything; the hub alone is about 2,100.

## Hard rules (follow these)

1. Every stylesheet starts with `* { margin: 0; padding: 0; box-sizing: border-box; }`
2. Classes style, IDs wire up JavaScript
3. Vanilla only — no frameworks, libraries, or `var`
4. Build one section, then make it responsive before moving on
5. Semantic HTML, one `h1` per page
6. Convert form input with `Number()` before doing math
7. Never edit a shared class — clone it
8. Call a function or it never runs

Inspired from this video.
