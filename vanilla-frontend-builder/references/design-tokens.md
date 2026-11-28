# Design tokens, layout primitives, and visual polish

Everything visual lives here. The rule under all of it: **a value appears once, in `:root`, and everywhere else is `var()`.** If you find yourself typing a hex code or a pixel value below the token block, stop — add a token.

## 1. Reset and tokens

```css
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  /* Palette — the navy, accent and teal below are fallback defaults; replace them with the brief's own brand colours when it specifies any. */
  --color-primary:   #022c58;
  --color-accent:    #0076dc;
  --color-teal:      #078f83;
  --color-bg-page:   #f7f6f3;
  --color-surface:   #ffffff;
  --color-text:      #102238;
  --color-border:    #cbd5e1;
  --color-error:     #dc2626;

  /* Radii */
  --radius-card:     14px;
  --radius-control:  7px;

  /* Elevation */
  --shadow-card:     0 4px 20px rgba(2, 44, 88, 0.08);

  /* Layout */
  --container-max:   1280px;
  --space-section:   clamp(2rem, 4vw, 3.5rem);

  /* Type */
  --font-body:       system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --text-body:       clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
  --text-h1:         clamp(2rem, 1.4rem + 3vw, 3.5rem);
  --text-h2:         clamp(1.5rem, 1.2rem + 1.5vw, 2.25rem);
}
```

`*::before` and `*::after` are in the reset deliberately — `box-sizing` does not inherit, so without them every pseudo-element reverts and a bordered `::after` underline grows wider than its parent. This is the single most common cause of "my underline sticks out".

### Base body

```css
body {
  font-family: var(--font-body);
  font-size: var(--text-body);
  line-height: 1.5;
  color: var(--color-text);
  background: var(--color-bg-page);
  -webkit-font-smoothing: antialiased;
}

img, video, iframe { max-width: 100%; display: block; }
```

Headings take their size from a token, so a breakpoint never needs a heading override:

```css
h1 { font-size: var(--text-h1); line-height: 1.1; }
h2 { font-size: var(--text-h2); line-height: 1.2; margin-bottom: 1rem; }
h3 { font-size: 1.25rem; line-height: 1.3; }
p { max-width: 65ch; }
```

`display: block` on media kills the inline-baseline gap that otherwise adds ~4px of unexplained space under every image — the usual culprit behind a section that is "mysteriously 4px too tall".

### Typography

One family, or two that are clearly distinct — never two near-identical sans-serifs. Set the scale once with `clamp()` and let every heading inherit its size from a token; do not hand-tune `px` per breakpoint. Body copy is capped at `max-width: 65ch`; without a measure cap, text runs 120+ characters on a wide screen and becomes unreadable.

Do not accent a single word in a heading with a different colour or italic — it is the commonest tell of a generated page. Do not use ALL CAPS as a label style. Do not add an eyebrow label above a heading unless the content genuinely needs a category.

### Choosing a direction

Before writing component CSS, name the page's job and write four lines: the palette (4–6 named hex values, already in `:root`), the typefaces and their roles, the layout concept in one sentence, and the principle that makes this page distinct from any other page you could have built for a similar brief.

Then test it: would this plan come out the same if the brief were for any other site in the same category? If yes, it is a default, not a choice — revise the part that is generic and say what you changed. Spend boldness in one place; one memorable element, everything around it quiet.

Avoid these defaults, which appear regardless of subject: a warm cream background with a high-contrast serif and a terracotta accent; a near-black background with one acid accent; an identical rounded card for every piece of content; a tracked-out ALL-CAPS eyebrow above every heading; a mono face for small labels; a `→` appended to every link. Each is legitimate for some briefs — but only when the content asked for it.

### Spacing

Every margin, padding, and gap comes from the section token or a `rem` multiple of `0.25rem`. `padding: 13px` and `margin-top: 2.3rem` are not on any scale and will drift as the page grows.

## 2. Layout primitives

### Page container

```css
.container {
  max-width: var(--container-max);
  width: 100%;
  margin-inline: auto;
  padding-inline: 1.25rem;
}
```

Place it inside `<main>`. `<header>` and `<footer>` stay full-bleed and put their own `.container` inside — otherwise a full-width background band and a centred content column fight each other and you end up with nested widths.

### Hero showcase

```css
.showcase {
  --tint: color-mix(in srgb, var(--color-primary) 55%, transparent);

  background-image: linear-gradient(var(--tint), var(--tint)), url("../img/hero.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  min-height: 500px;
  display: grid;
  place-items: center;
  padding: var(--space-section) 1.25rem;
}

.showcase h1 { color: var(--color-surface); max-width: 20ch; }
```

Two things are load-bearing:

- **The gradient tint comes first**, before `url(...)`. Reversed, the image paints over the tint and white text becomes unreadable wherever the photo is light. Alpha of `0.5` or higher is the floor for text contrast over an arbitrary photo.
- **`min-height`, not `height`.** Fixed height plus wrapped mobile text overflows the container downward and the text spills over the next section. `min-height` lets the box grow.

Never set the hero to `height: 100vh`. On mobile browsers `100vh` includes the retracting URL bar, so the bottom 60–100px is permanently off-screen. Use `100dvh` if you genuinely want viewport height; for a showcase, `min-height` with a concrete value is better.

### Alternating feature bands

```css
.band {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.band-media,
.band-text { flex: 1; }

/* Mobile-first: stacked is the base, row is the upgrade */
.band { flex-direction: column; }

@media (min-width: 769px) {
  .band { flex-direction: row; }

  /* Desktop only: swap sides on even bands */
  .band:nth-child(even) .band-media { order: 2; }
}
```

`order` flips the visual side without moving the element in the DOM, so screen-reader and tab order stay image-then-text on every band. Rewriting the HTML for every other band to reverse it does exactly the opposite and is why so many alternating layouts read backwards to a keyboard user.

`flex: 1` on both children is what makes them equal halves. Without it the column with more text takes more width and the photo appears to shrink page to page.

### Card grids

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.25rem;
}
```

`auto-fit` + `minmax` collapses to one column on narrow screens with no media query at all — the grid recomputes from the available width. Use it for any uniform card row.

For an asymmetric featured layout, use explicit tracks:

```css
.feature-grid { grid-template-columns: 1fr; gap: 1.25rem; }

@media (min-width: 769px) {
  .feature-grid { grid-template-columns: 1fr 1fr 1fr 2fr; }
}
```

Explicit `fr` tracks do not collapse on their own, so this one needs a breakpoint where the `auto-fit` grid did not — and it is written mobile-first like every other query.

### Cards

```css
.card {
  background: var(--color-surface);
  border-radius: var(--radius-card);
  box-shadow: var(--shadow-card);
  padding: 1.5rem;
  overflow: hidden;   /* keeps a rounded corner from being squared off by a child image */
}
```

One radius value across all cards, one shadow. Varying radius per card because one "looked better" produces the rounded-everything look that reads as templated. If a card needs a different radius, it is a different component — name it as one.

`overflow: hidden` is required when the card's first child is an image that should follow the corner. Without it the image's square corner sits on top of the card's rounded one.

## 3. Interactive states and accessibility

### Buttons and form controls

```css
.btn {
  font: inherit;
  border: 0;
  border-radius: var(--radius-control);
  padding: 0.75rem 1.5rem;
  background: var(--color-primary);
  color: var(--color-surface);
  cursor: pointer;
}

.btn--accent { background: var(--color-teal); }

.input,
.textarea {
  font: inherit;
  width: 100%;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-control);
  padding: 0.7rem 0.9rem;
  background: var(--color-surface);
}

.input.is-invalid { border-color: var(--color-error); }

.error-message {
  color: var(--color-error);
  font-size: 0.875rem;
  margin-top: 0.35rem;
}
```

`font: inherit` on both is load-bearing: form controls do **not** inherit the page font by default, so an un-styled `<input>` renders in the browser's 13px sans while the surrounding body copy is a 16px system stack. This one line is the difference between a form that looks designed and one that looks bolted on.

`--radius-control` is deliberately smaller than `--radius-card`. Controls and cards at the same radius is one of the flattening tells of a templated design — the hierarchy of corner radii carries information about scale.

Never remove the border and rely on a background change to indicate an invalid field. The border colour changes and an error message appears; either alone is insufficient.

### Focus

```css
:where(a, button, input, textarea, select, [tabindex]):focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
  border-radius: inherit;
}
```

`outline-offset: 2px` keeps the ring clear of the element's own border so it stays visible on a bordered control. `border-radius: inherit` makes the ring follow a rounded button instead of drawing a rectangle around it.

`outline: none` with no replacement is the single most common accessibility defect in hand-written CSS. If a design calls for no visible ring on mouse, use `:focus-visible` — never `:focus { outline: none }`.

### Hover

```css
.card,
.btn {
  transition: transform 160ms ease, box-shadow 160ms ease;
}

@media (hover: hover) {
  .card:hover {
    transform: translateY(-2px);
    box-shadow:
      0 10px 28px color-mix(in srgb, var(--color-primary) 14%, transparent);
  }
}
```

Guard hover behind `@media (hover: hover)`. On a touch device a hover style fires on tap and sticks until the next tap elsewhere, which reads as a stuck, selected state.

### Motion

Respect the user's setting:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Use one orchestrated motion moment per page, not a fade-and-slide on every section. Motion that answers a user action — a menu opening, a panel expanding, an error appearing — is welcome because it shows what changed. Motion that plays on scroll regardless of the user is decorative noise.

### Colour and state

- Contrast: 4.5:1 for body text, 3:1 for text at 24px+ or 18.66px bold, and 3:1 for borders and icons that carry meaning.
- Never encode state with colour alone. An invalid field gets a red border **and** an error message; a required field gets a marker **and** the word.
- Do not use pure `#000` on `#fff` for long body passages — it over-drives contrast and fatigues. `--color-text` on `--color-surface` is the intended pair.

### Images

Never set `width`/`height` attributes to a value that differs from the intrinsic aspect ratio — the image distorts. Set the CSS and let the browser derive the height:

```css
.figure img {
  width: 100%;
  height: auto;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: var(--radius-card);
}
```

`aspect-ratio` reserves the box before the image loads, so the layout does not jump — the second-most-common cause of a broken-feeling page after the focus ring.

For an embedded video, wrap the iframe:

```css
.video-frame {
  aspect-ratio: 16 / 9;
  width: 100%;
  border-radius: var(--radius-card);
  overflow: hidden;
}

.video-frame iframe {
  width: 100%;
  height: 100%;
  border: 0;
}
```

A raw `<iframe width="560" height="315">` is 560px wide no matter how narrow the viewport is. It is the single most common cause of horizontal scroll on mobile — the page has one 560px child in a 320px window.

## 4. States, not just the happy path

Every component that can be empty, loading, or failed needs a designed version of that state. A blank region reads as a bug.

- **Empty** — a short explanation and the action that fills it. "No projects yet. Create one to get started." plus the button.
- **Loading** — a skeleton or a `role="status"` message. Not a spinner in place of content that already has a known shape.
- **Error** — what failed, in the product's voice, and how to recover. Give it `role="alert"` so it is announced.

Use realistic placeholder text. "Lorem ipsum" and "Card title" hide the two things real copy exposes: length and wrapping.
