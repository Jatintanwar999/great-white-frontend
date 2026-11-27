---
name: frontend-web-dev-course
description: Frontend web development coding standard and reference distilled from an 11h47m "Frontend Web Development Full Course for Beginners – HTML, CSS & JavaScript" video by Practical Web Dev. A short hub: hard agent rules for writing vanilla HTML/CSS/JS, the routing table to load only what a task needs, and a quick-reference index. Detailed material lives in references/html.md, css.md, js.md and timestamps.md. Use when writing or explaining vanilla frontend code, or when teaching HTML, CSS or JavaScript concepts in course order.
---

# Frontend Web Development — HTML, CSS & JavaScript

**Source video:** [Frontend Web Development Full Course for Beginners – HTML, CSS & JavaScript](https://www.youtube.com/watch?v=zoPcpD0EEMs)
**Channel:** Practical Web Dev · **Length:** 11:47:19 · **Published:** 2026-09-11 · **80 chapters**

A coding standard and reference taken from one video. Nothing here is imported from elsewhere and nothing is invented; where the instructor never stated a value, or the auto-caption garbled one, the reference files say so instead of guessing.

This file stays short on purpose. The material lives in four reference files — open only the one the task needs.

## Agent Rules

Hard rules for writing frontend code under this skill. They come from the instructor's stated doctrine, not from general convention. Follow them unless the user explicitly asks otherwise.

1. **Start every stylesheet with the universal reset.** Nothing above it.
   ```css
   * { margin: 0; padding: 0; box-sizing: border-box; }
   ```
   Without it, browser default margin and padding fight every value you set.

2. **Classes style, IDs wire up JavaScript.** Anything CSS targets gets a `class`; anything JavaScript selects gets an `id`. No ID selectors in CSS, no class selectors in JS.

3. **Vanilla only — no frameworks, libraries, or `var`.** No Bootstrap, Tailwind, React or jQuery. In JavaScript, `const` by default, `let` only for a value that genuinely gets reassigned, never `var`.

4. **Build one section, then make it responsive before moving on.**
   ```css
   @media (max-width: 768px) { /* this section's overrides only */ }
   ```
   Never save responsiveness for the end. Override only what must change — the rest cascades in from the desktop rules.

5. **Semantic HTML first, one `h1` per page.** Use `header`, `nav`, `main`, `footer`, `section`, `article`, `figure`/`figcaption`, `form`, `label`. Reach for `div` only when nothing semantic fits. Every `<img>` carries a real `alt`.

6. **Convert form input before any arithmetic.** `.value` is always a string, even on `type="number"`. Wrap it — `Number(billInput.value)` — or `"100" + 20` gives `"10020"`.

7. **Never edit a shared class to suit one page.** Clone it, rename it, strip what you do not want. Editing the original silently changes every page that uses it.

8. **Call a function or it never runs, and end every declaration with `;`.** A function that is written and saved is inert until invoked. One missing semicolon breaks the whole stylesheet, not just that rule.

## Which reference file to open

| Open | When the task involves | Size |
|---|---|---|
| [`references/html.md`](references/html.md) | Tags, elements, attributes, semantics, boilerplate, images, headings, figures, iframes, forms, multi-page linking, the site build | ~380 lines |
| [`references/css.md`](references/css.md) | Selectors, reset, box model, flexbox, grid, display, media queries, `::after`, hamburger menu, background images, page styling | ~1,100 lines |
| [`references/js.md`](references/js.md) | Variables, DOM, functions, events, data types, `.value`/`.trim()`, `.textContent`, `.toFixed`, conditionals, validation, the two app builds | ~900 lines |
| [`references/timestamps.md`](references/timestamps.md) | You need the moment in the video a topic is taught | ~100 lines |

Load one. Load two only when the task genuinely spans them — a full page build touches HTML and CSS, a form touches all three.

## The three projects the course builds

1. **Great White Sharks HQ** — a multi-page static site: `index.html`, `about.html`, `blog.html`, `contact.html`, one `style.css`, one `img/` folder. Built HTML-first, then restyled until mobile responsive.
2. **Tip Calculator** — bill amount + tip percentage in, formatted currency out. Carries the whole first pass of JavaScript.
3. **Custom Form Validation** — signup form with per-field red borders and generated error messages, regex email check, password-length and password-match checks.

## The instructor's working doctrine

- **Project-first, no theory dumps.** Learn a concept the moment the project needs it, use it, move on. Overlearning is named as the biggest reason beginners quit.
- **HTML is not optional even in an AI era.** Every framework compiles down to HTML; reading and troubleshooting markup is the transferable skill.
- **HTML and CSS are not separable.** Expect to restructure HTML while adding CSS. That is normal, not a mistake.
- **One problem at a time.** Restyle and refactor section by section rather than rewriting the page.
- **File naming:** lowercase, dashes between words (`html-website`, `style.css`, `main-homepage-shark.jpeg`).
- **Pixel-perfection is not the goal.** There is no design file; values are eyeballed against a mockup and tuned in devtools.
- **Rewriting a project from scratch, without AI, occasionally, is how the skill stays sharp** (his closing advice).

## Quick reference — where each thing is taught

Section names below resolve to headings inside the reference file for that part.

| Want | File | Section |
|---|---|---|
| Tag vs element vs attribute | html | Tags vs elements · Attributes |
| The boilerplate you type with `!` + Tab | html | Document structure (boilerplate) |
| Semantic layout tags | html | Semantic landmarks: header, nav, main, footer, div |
| A nav bar | html | Navigation links and lists |
| Image sizing | html | Images: img, src, alt, width, height |
| A form | html | Forms: form, input, textarea, label |
| Kill browser default spacing | css | CSS reset (first thing in every project) |
| Side-by-side layout | css | Flexbox |
| Margin vs padding confusion | css | The box model |
| `margin: auto` centring | css | Shorthand vs longhand spacing · The reusable styling kit |
| Same-height columns / card rows | css | Introduction to CSS Grid · The card grid |
| Mobile layout | css | Media queries · Making the showcase responsive |
| A menu with no JS | css | CSS-only hamburger menu |
| Text over a photo | css | Full-width showcase with a background image |
| Save a value | js | Variables — `let` vs `const` |
| Grab an element | js | Selecting DOM elements — `getElementById` |
| React to a click | js | Events & event listeners |
| Read what the user typed | js | Reading input: `.value` |
| Why `"100" + 20` gives `"10020"` | js | Data types: string, number, boolean · Type conversion with `Number()` |
| Write text into the page | js | Updating the UI: `.textContent` |
| Show `$14.00` not `14` | js | String concatenation · Formatting with `.toFixed(2)` |
| Decide between two cases | js | Conditionals: `if / else if / else` |
| Stop a form reloading the page | js | Submit handling — `submit` event + `e.preventDefault()` |
| Red borders and error text | js | Creating error messages dynamically — `showError(input, message)` |
| Email format check | js | Email validation with a regular expression |
| Whitespace-only input accepted | js | `.trim()` |

## Caveats

- The transcript is **YouTube auto-generated**, so it is spoken prose, not typed code. The instructor says property names out loud ("justify content", not `justify-content`); code in the reference files is reconstructed from what he dictated, and reconstructions are marked where the caption was ambiguous.
- **A few values are irretrievably garbled** — some hex colours, the email regex literal, and a handful of pixels he read off screen without saying aloud. Each is flagged inline as "garbled" or "not recoverable". Do not present those as his exact values.
- The video shows code on screen that is never spoken. Anything that looks like a complete file is assembled from his dictated lines, not transcribed from a recording.
- Promotional links from the video are omitted.
