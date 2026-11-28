# Verification checklist

Two parts: how to debug when something is broken, and what to check before claiming the work is finished. Both are gates, not suggestions.

## Part 1 — Systematic debugging

### The rule

**Find the root cause before writing a fix.** A fix applied to a symptom that you do not understand will work sometimes, fail silently the rest, and leave the real defect in place. The first fix sets the pattern for every fix after it.

If you catch yourself thinking "let me just try changing this and see", you have skipped the investigation. Go back.

### The loop

**1. Reproduce it exactly.**

State the trigger: which page, which viewport width, which click, which input value. If you cannot reproduce it on demand you cannot verify a fix, and any change you make is a guess. For a layout bug, reproduce it in devtools with an explicit viewport width rather than resizing the window by hand — the exact pixel matters.

**2. Read the actual evidence.**

- Console: the full error and stack trace, not the first line. Click through to the source line.
- Devtools Elements: the computed styles, not the authored rule. A rule you wrote that is overridden by a more specific one still shows in the stylesheet and not in the computed panel — this is the answer to most "my CSS isn't applying" bugs.
- Network: 404s on `css/`, `js/`, or `img/` paths. A missing stylesheet and a broken stylesheet look identical on screen.

**3. Isolate the failing layer.**

The failure is in markup, styling, or behaviour. Prove which one:

- Remove the CSS link — does the problem persist? If yes, it is HTML.
- Remove the script — does it persist? If yes, it is not the JS.
- Toggle the class or attribute in devtools directly. If the fix works there, your CSS is right and your JS is not applying it.

Do not edit all three at once. You will not know which change worked, and you will have introduced two more variables.

**4. Form one hypothesis and test it minimally.**

"I think the nav is hidden because `.site-nav` has `display: none` that the `is-open` rule does not override, because the media query block comes before the base rule." Then make the single smallest change that proves or disproves it.

One variable at a time. If it worked, that was the cause. If it did not, form a new hypothesis — do not stack a second fix on top of the first, because now you have two unknowns.

**5. Fix at the source.**

If a value is wrong because it was wrong in the token, fix the token. Patching the twelve places that consume it leaves the defect for the thirteenth consumer.

**6. Verify, and check for regressions.**

Apply the Part 2 gate. A fix that breaks a different page is not a fix.

**If three fixes have failed, stop fixing.** Three failed hypotheses pointing in different directions means the structure is wrong, not the detail. Say so and reconsider the approach rather than trying a fourth.

### DOM and CSS layout failure modes

| Symptom | First thing to check |
|---|---|
| Horizontal scrollbar on mobile | An `<iframe>`, `<img>`, or fixed-width child wider than the viewport. Add `max-width: 100%` and `overflow-x: hidden` on the body as a diagnostic — if the bar disappears, the offending child is still there and needs a real fix |
| Element not centred | `margin-inline: auto` needs a `width` or `max-width` — a block child is already full width, so auto margins compute to 0 |
| Flex child overflowing its parent | Flex items default to `min-width: auto`; a long word or wide child refuses to shrink. `min-width: 0` on the flex child fixes it |
| Margin collapsing through a parent | Adjacent vertical margins collapse; use padding, or `display: flow-root` on the parent |
| `position: absolute` escaping its box | The ancestor has no `position: relative` |
| `z-index` doing nothing | The element is not positioned, so `z-index` does not apply |
| Text over a photo unreadable | The gradient is painted under the image instead of over it — order in `background-image` |
| Layout jumping on load | Image has no `aspect-ratio` or reserved `width`/`height` |
| Full-height section cut off on mobile | `100vh` instead of `100dvh` |
| Styles from one page leaking into another | A shared class was edited for a single page. Clone it under a new name |
| Everything 4px too tall | An inline `<img>` sitting on the text baseline — `display: block` |
| Underline wider than its text | `::after` has no `box-sizing: border-box` from the reset (missing `*::before, *::after`) |

## Part 2 — Pre-flight gate

Run every box below before saying the work is done. Each one is checkable from the browser in under a minute. If you have not checked it, you do not know it passes.

### HTML semantics

- [ ] Exactly one `<h1>` per page.
- [ ] Heading levels descend in order — `h1` → `h2` → `h3`, no skips, chosen for structure rather than for size.
- [ ] Landmarks used: `<header>`, `<nav>`, `<main>`, `<footer>` present and not nested wrongly.
- [ ] Every content `<img>` has `alt` describing what it shows; decorative images have `alt=""`.
- [ ] Every form control has a `<label for="...">` bound to its `id`.
- [ ] All interactive controls are real `<button>` or `<a>` elements, not `<div>` with a click handler.

### Responsive

- [ ] No horizontal scrollbar at `320px`, `768px`, or `1280px`. Check by setting the devtools viewport to those exact widths and scrolling to the bottom of the page.
- [ ] No fixed-width child (iframe, image, table, preformatted block) wider than its container.
- [ ] Text does not overflow its container at the narrowest width — no clipped or overlapping headings.
- [ ] No content is unreachable because a `100vh` section pushed it off-screen.
- [ ] Images keep their aspect ratio at every width — nothing stretched or squashed.
- [ ] Nav collapses to the toggle below `768px` and the toggle opens and closes it.

### Contrast and readability

- [ ] Body text meets 4.5:1 against its background; large text and UI borders meet 3:1.
- [ ] Text over a photographic background sits on a dark tint of at least `0.5` alpha.
- [ ] Body copy is capped near `65ch` and set at `line-height: 1.5` or greater.
- [ ] No information is carried by colour alone — invalid fields have a message, states have text or an icon.
- [ ] Placeholder and muted text are still readable; grey-on-grey is a failure, not a style.

### Keyboard and focus

- [ ] Tab from the top of the page reaches every interactive element in a logical order, with no focus traps and no unreachable controls.
- [ ] Every focused element shows a visible ring — no `outline: none` without a `:focus-visible` replacement.
- [ ] The mobile nav toggle is a `<button>` with `aria-expanded` that flips on every click and an `aria-label` that changes with state.
- [ ] The nav is reachable and operable with the keyboard while the menu is open.
- [ ] Errors are announced — `role="alert"` on messages, `aria-invalid="true"` on the field.
- [ ] `prefers-reduced-motion` is respected; no essential information depends on an animation.

### Form and JavaScript integrity

- [ ] Submitting empty triggers an error on every required field, not a silent no-op.
- [ ] Submitting whitespace-only (`"   "`) fails the same way as empty.
- [ ] Numeric inputs: `0`, a negative value, and an out-of-range value each produce the intended behaviour, not `NaN` or `$0.00`.
- [ ] Submitting twice does not stack error messages.
- [ ] Mismatched password confirmation reports the error on the confirm field.
- [ ] Successful submit resets the form and shows an inline success message — no `alert()` anywhere.
- [ ] Zero console errors and zero console warnings on load and on every interaction.
- [ ] Every handler actually runs — a listener passed with `()` instead of a reference fails silently.

### Links and assets

- [ ] Every `<nav>` link, CTA, and footer link resolves to a real file.
- [ ] Every relative path (`css/`, `js/`, `img/`) resolves from the page that references it — a page in a subfolder needs `../images/x.jpg`, not `images/x.jpg`.
- [ ] The current page is marked with `aria-current="page"` and the `.active` class.
- [ ] Shared header and footer markup is identical across pages.
- [ ] No 404s in the devtools Network panel on load.

### Reporting

When you finish, state what you actually ran and what you saw. "Checked at 320/768/1280, no horizontal scroll, tabbed through every control, no console errors" is a verification. "Should be working now" is not — and a claim without the check behind it is the one thing this checklist exists to prevent.
