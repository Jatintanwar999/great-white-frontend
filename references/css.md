# CSS — reference

Part 2 of the [Frontend Web Development Full Course](../SKILL.md). Covers rule syntax, the three ways to attach CSS, the reset, selectors, colours, flexbox, the box model, spacing shorthand, fonts, display types, `::after`, media queries, the CSS-only hamburger menu, background-image showcases, CSS Grid, and page-by-page styling.

**Video:** 1:47:04 – 8:04:50

## What CSS is, and the shape of a rule

- CSS = **Cascading Stylesheets**. HTML gives structure; CSS controls look and feel.
- Every rule: **selector → `{` → declarations → `}`**. All CSS lives between the curly braces.
- Declaration = `property: value;` — colon after the property, **semicolon after every declaration**.
- He writes one declaration per line ("stacked") for readability, and orders rules to match the order elements appear in the HTML.
- A missing semicolon breaks the whole stylesheet, not just one rule — "one mistake will actually break your whole CSS page."

```css
h1 {
  color: red;
  text-align: center;
}
```

- `text-align: center` aligns the text inside the element horizontally.

## Attaching CSS to the page: three ways

**1. External stylesheet — the one to use.** A `<link>` in `<head>`, placed below the last `<meta>` and above `<title>`. VSCode's `link` + Tab snippet auto-fills `rel="stylesheet"`; you supply the filename in `href`. Convention: name the file `style.css`.

```html
<link rel="stylesheet" href="style.css">
```

**2. Internal — `<style>` block in `<head>`.** Works, but "bad for organization, not best practice."

**3. Inline — `style` attribute on the element.** No braces, only declarations.

```html
<h1 style="color: yellow;">…</h1>
```

Precedence statements he actually makes:
- Inline styles **always override** an external sheet.
- A `<style>` block in the HTML file **overrides** an external sheet — "whatever is directly on the HTML page … is going to supersede anything that's on an external file."
- Verdict: keep 100% of CSS in the external file; use the other two only when forced.

He gives no numeric specificity hierarchy (id > class > element) in these chapters — his only precedence claims are the inline/internal-beats-external ones above.

## Selectors

Three ways to select, in his order:

| Type | Syntax | Notes |
|---|---|---|
| Element | `h1 { }`, `header { }` | Use when only one of that element exists on the page |
| Class | `.classname { }` — dot prefix | "The most common." Reusable across many elements |
| ID | `#idname { }` — hash prefix | Least common; "more strict" |

- Use class/ID instead of element selectors whenever the element could appear more than once (`nav`, `ul`, `li`, `a`).
- An element can carry **multiple classes**, separated by spaces in the `class` attribute; it receives the styles from all of them.
  ```html
  <a class="nav-link active" href="#">Home</a>
  ```
- IDs should be unique — one element per ID name is best practice.
- His habit: **classes for CSS, IDs for JavaScript.**
- Compound and sibling selectors used in the project (he does not name them as a category, just writes them):
  - `.nav-link.active` — the element that has both classes.
  - `#menu-toggle:checked + .hamburger + nav` — see the hamburger section.

## CSS reset (first thing in every project)

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

- `*` = select everything.
- Every browser ships default margin and padding (space between headings/paragraphs, inset around images). The reset zeroes it so you control all spacing yourself.
- `box-sizing: border-box`: his explanation is deliberately shallow — without it, "some other weird stuff might happen with margin and padding to where your spacings aren't going to be exactly what you want them to be." Rule of thumb: "you always want it to border box." He does not go into the content-box arithmetic.
- After the reset, block elements still stack — that's display behaviour, not margin.

## CSS comments

```css
/* single line, or multi-line
   spanning as many lines as you like */
```

- Shortcut in VSCode: **Cmd + /** (Mac), **Ctrl + /** (PC).
- Use them to label sections ("global styles", "header/nav", "media queries") and to disable a line while testing.
- He keeps a section header comment above each block of rules because the file grows to hundreds/thousands of lines.

## Colors

- `color` — text colour. `background-color` — the area behind the element.
- Four written forms:
  - name: `blue`
  - hex: `#022c58` (hash + letters/numbers) — his default choice
  - `rgb(r, g, b)`
  - `rgba(r, g, b, 0.5)` — the fourth value is alpha; `0.5` makes it semi-transparent
- Project values: header background `#022c58` (dark blue); active-link underline a light blue hex he reads as "zero zero BFF" (digits uncertain).

```css
header {
  background-color: #022c58;
}
```

## Flexbox

- Flexbox exists to put items **side by side**. Before it, this was very hard.
- `display: flex` goes on the **container / parent element**, not the items. All direct children become flex items and lay out in a row by default.
- Every element is a box. A block element's box stacks; to get its children side by side the flex must go on the box that directly contains them. In this project `header` contained `.logo-area` and `nav`, so `header` got flex; the links inside the `ul` needed `.main-nav-list` to get flex separately.

**`justify-content` — horizontal (main axis):**

| Value | Effect |
|---|---|
| `flex-start` | everything to the left |
| `center` | centred |
| `space-between` | evenly spaced, pushed as far apart as possible (first and last at the edges) |
| `space-around` | spaced with space around each item, but not fully edge-to-edge |
| `space-evenly` | each item spaced out evenly |

**`align-items` — vertical (cross axis):**

| Value | Effect |
|---|---|
| `flex-start` | aligned to the top |
| `center` | vertically centred — "the most common thing" |
| `flex-end` | pushed to the bottom/end |
| `stretch` | stretches each item to fill the container |
| `baseline` | he names it, doesn't use it, doesn't explain it |

- `flex-direction` changes the axis. Default is `row` (side by side); `column` stacks items vertically. Used in the mobile menu to stack the nav links.

```css
header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

## The box model

Every HTML element is an imaginary box with four layers: **content → padding → border → margin**.

- **`padding`** = space *inside* the box, between the content and its border. "Padding moves content within the element."
- **`margin`** = space *outside* the box. "Margin moves the whole element." Adding `margin-left: 20px` to the header shifts the entire header; `padding-left: 20px` leaves the header where it is and pushes the logo and links inward.
- **`border`** sits between padding and margin; he uses it to visualise boxes.
- Debugging trick he states: put `border: 2px solid red` on `*` to see every element's box on screen, then delete it.

Longhand form he demonstrates:

```css
header {
  margin-top: 20px;
  margin-bottom: 20px;
  margin-left: 20px;
  margin-right: 20px;
  padding-left: 20px;
  padding-right: 20px;
}
```

## Shorthand vs longhand spacing

- **Longhand**: `margin-top`, `margin-right`, `margin-bottom`, `margin-left` written separately.
- **Shorthand, 4 values**: clockwise — **top, right, bottom, left**.
  ```css
  margin: 10px 20px 30px 40px; /* top right bottom left */
  ```
- **Shorthand, 2 values**: first = **top & bottom**, second = **left & right**. "The one I use most of the time."
  ```css
  padding: 0 25px; /* 0 top/bottom, 25px left/right */
  ```
- He also dictates a 3-value form by example — top, left/right, bottom — to place and centre the `::after` underline:
  ```css
  margin: 3px auto 0;
  ```
- Shorthand applies to any multi-value property, margin and padding being the common ones (`border` too).
- Project values: `header { padding: 0 25px; }`, `.nav-link { padding: 0 15px; }`.

## Fonts

- `font-family` on `body` cascades to everything — one declaration styles headings, paragraphs, links.
- List order: **first = the wanted font, the rest = fallbacks**. If the first can't load, the browser tries the next, then the next.
- Fallbacks matter most when fonts come from an external service (e.g. Google Fonts); with system fonts like Arial they're near-redundant. VSCode autocompletes a full stack for you.
- Browser default is a serif (Times New Roman-ish) — he calls it ugly and replaces it.
- `font-size` sets text size in px; `font-size: 14px` was used on the nav links to bring them closer to the mockup.
- `rem`: he states 1rem = 16px, so `3rem` = 48px.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
.nav-link {
  font-size: 14px;
}
```

## Width and height

- `width` / `height` set element size; used constantly for nav bars and images.
- Units he names: **px, %, rem, em, and `auto`** (browser decides). Further units are deferred.
- Logo sized with `width: 155px`.
- Header height found by trial: 25px → 35px → inspect in browser devtools and arrow-key the value → settled on `height: 42px`. His point: devtools is how you eyeball real values.

```css
.logo {
  width: 155px;
}
header {
  height: 42px;
}
```

## Block vs inline vs inline-block

**Block** — the default for most elements (div, header, p, section, footer, ul, li). Takes the full width available, always starts on a new line, stacks with its siblings.

**Inline-block** — sits next to other elements like inline (does not start a new line), is only as wide as its content, but **height and width are respected** and margin, padding and border can be set on it. This is the one you want for nav items. Setting `display: inline-block` alone changes nothing visually — it just grants the control needed for the `::after` underline.

**Inline** — does not start a new line, and **`height`/`width` are ignored**. Examples he gives: `a`, `img`, `span`, `label`, `em`.

```css
.nav-link {
  display: inline-block;
}
```

## Active-link underline with `::after`

Goal: a small coloured bar under whichever nav link matches the current page. Only the link carrying the extra `active` class gets it.

```css
.nav-link.active::after {
  content: "";
  display: block;
  background-color: #022c58;
  width: 35px;
  height: 2px;
  margin: 3px auto 0;
}
```

How it works, step by step:
1. `::after` = pseudo-element; styles are applied to an element created **immediately after the link's content**. It needs a `content` value to exist.
2. `content: ""` creates it as an empty, invisible element.
3. `display: block` makes it stack on its own line, underneath the text, and makes width/height applicable.
4. `background-color` + `width` + `height` make it visible as a bar. He starts at 30px wide / 2px tall, then widens to 35px.
5. `margin: … auto …` — a block with a fixed width and `auto` left/right margins centres itself horizontally. `3px` (originally 5px) top margin drops it off the text.
- Tweak by eye against the mockup; nothing here is a spec value.

## Media queries

- Syntax: `@media (max-width: Npx) { … }` or `@media (min-width: Npx) { … }`.
- **`max-width`** — styles apply at that width *and below*; everything above uses the desktop rules. He prefers this ("I'm a max-width guy"); `min-width` is the inverse (applies at that width and above).
- Everything declared outside the media query still applies inside it — the cascade means you only override the properties that must change, not the whole rule.
- Example he shows: `@media (min-width: 1200px) { h1 { font-size: 3rem; } }` → 48px headings on screens ≥ 1200px.
- Project breakpoint: he opens with **`max-width: 768px`**, tests at iPad-mini width, then tightens it to **`760px`**. Device testing done with the devtools device toolbar.
- Convention he follows: keep all media queries in their own commented block at the bottom of the stylesheet.

```css
@media (max-width: 760px) {
  body {
    /* mobile-only overrides */
  }
}
```

## CSS working rules and gotchas

- Reset first, in every project, before any other CSS.
- Always end declarations with `;`. One omission kills the stylesheet.
- Copy-paste class names and IDs into CSS — a single typo silently breaks the rule.
- Write rules in the order the elements appear in the HTML; comment each section.
- Build one section, immediately add its media query and make it responsive, then move on — never leave responsiveness for the end.
- Flexbox belongs on the parent container of the items to be aligned; a block child keeps stacking until its own container gets `display: flex`.
- `position: absolute` on a child needs `position: relative` on the ancestor you want it positioned against.
- Browsers' default margin/padding, list bullets (`ul`), link underlines (`a`), and serif body font all need explicit removal — his global rules:

```css
a {
  text-decoration: none;
}
.main-nav-list {
  list-style-type: none;
}
```

- `list-style-type` values he names: `disc` (default for `ul`), `circle`, `decimal`, `none`.
- Use devtools' inspect panel to find real heights/widths instead of guessing; drag values with the arrow keys.
- On mobile testing: content elsewhere on the page may overflow and distort the view — a page-wide symptom that is not the navbar's fault.

**Responsive layout.** The hamburger menu, the full-width background-image showcase, and the breakpoints that tie them together.

## CSS-only hamburger menu

**Mechanism in one line:** a hidden `<input type="checkbox">` sits next to the nav; a visible `<label for="...">` toggles it; the `:checked` pseudo-class plus an adjacent-sibling combinator reveals the nav. No JavaScript, no `click` event — the browser's own label→checkbox behaviour does the toggling.

**Required DOM order** (inside `<header>`, *below* the logo, *above* `<nav>`): input → label → nav. The selector he writes chains two `+` combinators, so these three must be **consecutive siblings** in that exact order.

```html
<header>
  <div class="logo-area">...</div>      <!-- existing logo -->

  <!-- mobile menu code start -->
  <input type="checkbox" id="menu-toggle">
  <label for="menu-toggle" class="hamburger">&#9776;</label>
  <!-- mobile menu code end -->

  <nav>
    <ul class="main-nav-list">
      <li><a class="nav-link" href="...">...</a></li>
    </ul>
  </nav>
</header>
```

- `id="menu-toggle"` — hyphenated; "toggle" because it flips state on repeat clicks. He introduces IDs here: one unique name per element, while classes repeat.
- `for="menu-toggle"` on the label is what *connects* the two elements. Clicking the label checks/unchecks the checkbox; clicking it again closes the menu. He states this explicitly as the entire behaviour behind the scene, and demonstrates the pairing by clicking the glyph and watching the box tick.
- `&#9776;` is the hamburger glyph (three bars) — an HTML entity/unicode codepoint, not an icon font or image. He notes this avoids an extra CDN request vs. Font Awesome.
- The checkbox stays in the DOM (behaviour intact) but is hidden from view.

**Desktop / base CSS** — he keeps all of this up in the header/nav block, above the media queries:

```css
#menu-toggle {
  display: none;          /* ID selector: # not . */
}

.hamburger {
  color: white;
  font-size: 26px;        /* font-size, not width, is what enlarges the glyph */
  cursor: pointer;
  display: none;          /* hidden by default on desktop */
}

header {
  position: relative;     /* unlocks absolute positioning for the dropdown */
}
```

**Mobile block** — inside `@media (max-width: 768px)`:

```css
@media (max-width: 768px) {

  .hamburger {
    display: block;       /* only override what changes; the rest cascades */
  }

  nav {
    display: none;        /* hide the horizontal desktop nav */
  }

  /* open state — only when the hidden checkbox is checked */
  #menu-toggle:checked + .hamburger + nav {
    display: block;
    position: absolute;
    top: 100%;
    left: 0;
    width: 100%;
    background-color: #022c58;   /* same dark blue as the desktop navbar */
  }

  .main-nav-list {               /* the class he already gave the <ul> for the flex row */
    flex-direction: column;      /* row → column, stacks links vertically */
  }

  .nav-link {
    padding: 10px;               /* he tried 15px, then 10px */
    text-align: center;
  }
}
```

**Why each declaration matters**
- `.hamburger { display: block }` is the *only* property changed from the base rule — he pastes the block in, then changes one line, stressing that everything above the query is inherited because CSS cascades; you never restate what stays the same. He demonstrates the cascade first by putting `body { background-color: yellow }` in the query and watching the page go yellow only under 768px, then deleting it.
- `nav { display: none }` hides the horizontal desktop nav with the plain element selector; the open-state rule above restores it to `block` when the checkbox is checked.
- `header { position: relative }` by itself changes nothing visually — it exists only to unlock `position: absolute` for the nav. He explains `top: 100%` as "go as far top as you can go, which in this case is just our header" (the panel starts at the header's bottom edge); `left: 0` = flush left of the header; `width: 100%` = full width so the panel reads as an extension of the navbar.
- The panel appears to be inset from the viewport edge because the header already has horizontal padding — not because of the nav's own offsets.
- `flex-direction: column` on the list is the whole "stacked links" look; default is `row`.
- Absolute positioning makes the open menu overlay the content below instead of pushing it down. He notes the finished menu is not animated/pop-out like commercial sites ("ours isn't going to pop out and be that fancy").

> Note: he speaks the open-state selector as "menu toggle, colon, checked, plus hamburger, plus nav" and refuses to explain the combinator — the `#menu-toggle:checked + .hamburger + nav` form above is a literal transcription of that sequence, not a quoted snippet. He also writes `display: block` on `nav` separately "to see it" before the checked rule is complete. The label→input `for`/`id` pairing is stated plainly and is the load-bearing part; the sibling chain is inferred from his own DOM order (input, label, nav).

## Full-width showcase with a background image

Called a "showcase": the image is a CSS background so HTML text and a button can sit on top of it. HTML alone cannot do this.

**HTML change** — delete the existing `<img>`, promote the wrapper to `<section>`, rename the class `welcome-area` → `showcase`, and wrap the text in its own div so padding can be applied to one box:

```html
<!-- showcase start -->
<section class="showcase">
  <div class="showcase-text">
    <h1 class="home-h1">Welcome to Great White Sharks HQ</h1>
    <p class="showcase-p">...</p>
    <a href="about.html" class="showcase-btn">Explore the Deep &rarr;</a>
  </div>
</section>
<!-- showcase end -->
```

**Core CSS**

```css
.showcase {
  background-image: url("images/main-homepage-shark.jpeg");
  background-repeat: no-repeat;      /* kill the default tiling */
  background-position: center center;/* two values: centre both axes */
  background-size: cover;            /* fill the whole element area */
  height: 500px;                     /* tuning order: 500 → 400 → 300 → 450 (ch.2) → 500 final (ch.3) */
}

.showcase-text {
  color: white;
  padding-top: 40px;                 /* raised to 80 in ch.2, then back to 40 in the ch.3 desktop pass */
  padding-left: 50px;
}

.home-h1 {
  font-size: 72px;                   /* 48 → 62 → 72 across the two chapters */
  max-width: 800px;                  /* max-width, not width: wraps, never overflows */
}

.showcase-p {
  font-size: 18px;
  max-width: 400px;
  padding-top: 15px;
}

.showcase-btn {
  display: inline-block;             /* anchor is inline by default; needed for padding too */
  color: white;
  padding: 10px 18px;
  border-radius: 5px;                /* rounds the corners */
  margin-top: 20px;                  /* clears the paragraph above */
  /* background-color: blue from the mockup — hex is garbled in the transcript */
}
```

**Dark overlay so text stays readable** — a `linear-gradient` layered with the image. Two identical colour stops produce a flat tint; the last value (alpha) controls darkness (0.3 lighter, 0.7 darker; he settled on ~0.5, later a blue-tinted version):

```css
.showcase {
  background-image:
    linear-gradient(rgba(20, 20, 20, 0.5), rgba(20, 20, 20, 0.5)),
    url("images/main-homepage-shark.jpeg");
}
```

- Layering rule: the gradient must be listed **before** the `url()` in `background-image`, otherwise the photo paints over the tint. He describes adding it "after the background image" in speech; the working code paints the gradient on top.
- He later swapped the neutral grey overlay for a blue-tinted `rgba()` (exact values garbled in the transcript) to match the mockup.

**Global type tweak:** `p { line-height: 1.5; }` on all paragraphs — readable body text; he says the normal range is 1.5–1.7.

## Making the showcase responsive

Same `@media (max-width: 768px)` block; everything not overridden cascades down unchanged (so `background-repeat` and `background-size: cover` are simply not repeated).

```css
@media (max-width: 768px) {

  .showcase {
    background-position: 60% center;  /* keep the shark centred on a narrow crop */
    height: auto;                     /* stop the fixed height squashing the image */
    max-height: 400px;                /* but cap how tall it grows */
  }

  .showcase-text {
    padding-top: 30px;                /* was 40, down from a first try of 60 */
    padding-left: 25px;               /* was 50 */
  }

  .home-h1 {
    font-size: 42px;                  /* was 72 */
    max-width: 350px;                 /* was 800 — forces the wrap */
  }

  .showcase-p {
    font-size: 13px;                  /* was 18 */
    max-width: 350px;                 /* was 400 */
    /* he then switches to a percentage for mobile and lands on width: 80%
       (spoken as "go to 100... knock it down to like 80%") — whether this
       replaces max-width or sits alongside it is not clear from the audio */
    padding-top: 8px;                 /* was 15 */
  }

  .showcase-btn {
    padding: 8px 12px;                /* was 10px 18px */
    margin-top: 10px;
    margin-bottom: 20px;
  }
}
```

What changes and why:
- **Background:** position shifts to `60% center` to keep the subject framed; `height: auto` + `max-height: 400px` lets the block breathe on phones without a rigid 500px crop.
- **Type:** font sizes drop (H1 72 → 42, paragraph 18 → 13) and the H1's `max-width` tightens 800 → 350px so it wraps; for the paragraph he switches from px to a **percentage width (80%)** so it stacks more, and likes that better on mobile.
- **Spacing:** all paddings/margins step down; `margin-bottom` is added to the button to separate it from the section below.
- **Desktop carried over:** in the responsive chapter he re-tuned desktop values (H1 72px / max-width 800px, paragraph 18px, showcase padding-top back to 40px, height to 500px) and the mobile rules still held — he checks iPhone 10, iPad Pro and Galaxy S8 in device mode to confirm.
- **Final desktop polish (same chapter):** header `height: 65px`, `.nav-link { font-size: 16px }`, `.logo { width: 200px }` — not responsive rules, just matching the mockup.

## Media query breakpoints stated

| Value | Declared as | Applies to |
|---|---|---|
| 768px | `@media (max-width: 768px)` | the only breakpoint used — first for the navbar → hamburger, then reused for the showcase |
| 769 / 767 / 760px | tried back-to-back while testing on iPad mini | he wanted the mobile menu to survive iPad mini; settled on 760 while testing, but 768 is the value named throughout the build |
| `max-width` | orientation | he works "max-width first": styles inside apply at that width **and below**; desktop rules are the default outside the query |

- Explicitly stated preference: "I'm a max-width guy" — `max-width` queries, all values in `px`.
- No `min-width`, `em`, or additional breakpoints are introduced in these three chapters.

## Gotchas — responsive layout

- **Background images tile by default.** Without `background-repeat: no-repeat` the photo repeats across the element.
- **The showcase needs a `height`.** A background image is not an `<img>`; he has to set `height` on the section before the photo shows properly ("we need to give a height to this area… now we can really see the image"). On mobile `height: auto` stops it being squashed, and `max-height` caps it.
- **`background-size: cover` is what makes the image fill the whole area** — that is the only job he gives it here; `contain` is never discussed, so no tradeoff is claimed.
- **`background-position` takes two values**, e.g. `center center`, `top left`; he says you almost always want the image exactly centred in its container.
- **The label needs `for` matching the input's `id`.** That pairing is the entire no-JS toggle; get a name wrong and it silently stops working (his repeated warning: one typo and it "will ruin your page").
- **`position: relative` on the header must be there** before the absolute dropdown works; he adds it purely as the enabler and insists it changes nothing on screen by itself.
- **A single oversized child breaks every device-emulation screenshot.** The YouTube `<iframe>` in the page was too big and pushed the layout wide, making the mobile showcase look broken when its own rules were fine.
- **A missing semicolon breaks the rule it is in** — he hits this live on `cursor` and has to go back and add it.
- **The image path is relative** — `url()` points into the project's image folder; swapping `main-homepage-shark.jpeg` for `showcase-image` was a rename inside that same folder.

**Grids and repeating sections.** Repeating alternating bands, and CSS Grid for card rows.

## Alternating sections: the repeating flexbox pattern

Built against a mockup with three stacked "shark info" bands below the showcase. The whole job is one pattern, repeated, with the image/text order swapped.

**Markup skeleton (reconstructed from what he dictated):**

```html
<section class="shark-info-area">

  <!-- band 1: image first, text second -->
  <div class="shark-info">
    <div class="shark-info-image-container">
      <img src="..." alt="..." class="shark-info-image">
    </div>
    <div class="shark-info-text">
      <h2 class="shark-info-header">What's new in the great white world</h2>
      <div class="blue-line"></div>
      <p class="shark-info-p">...</p>
      <a href="blog.html" class="shark-info-btn">Read the latest news</a>
    </div>
  </div>

  <!-- band 2: same markup, figure moved BELOW the text div -->
  <div class="shark-info m-2">
    <div class="shark-info-text">...</div>
    <div class="shark-info-image-container">
      <img src="scuba-v2.jpg" alt="Scuba diver swimming with shark" class="shark-info-image">
    </div>
  </div>

</section>
```

**The flex rules that make the pattern:**

```css
/* outer wrapper: only spacing */
.shark-info-area {
  margin-top: 35px;
  background-color: #fff;
  padding: 20px;
  border-radius: 14px;
  box-shadow: <copied from a generator>;
}

/* the row itself */
.shark-info {
  display: flex;
  align-items: center;   /* vertical centring of image + text */
  gap: 30px;             /* his words: "padding, but they call it gap" */
}

/* both children get equal width */
.shark-info-image-container,
.shark-info-text {
  flex: 1;
}
```

- **Alternation is done in HTML, not CSS.** He opens the chapter saying he will show "a little CSS trick ... with just one extra CSS property" to flip the sides, then abandons it: "There's other ways to do it with CSS, but I want to make this really simple for you guys to understand what's going on." He moves the whole `<figure>`/image div below the text div so the bands flip-flop. **No `flex-direction: row-reverse` is used anywhere in this build.**
- `align-items: center` on the row — stated explicitly as the step that "put these flex side by side" together with `display: flex`.
- `flex: 1` on *both* children is what makes them "take up the same amount of space" — there is a "divider down the middle" plus the 30px gap separating them.
- Image at the container level: `width: 100%` (switched from px once it sat inside a flex child), `height: 200-260px` (he tries 300 → 200 → 260), `object-fit: cover` so it fills without stretching, `border-radius: 14px`.

```css
.shark-info-image {
  width: 100%;
  height: 260px;
  object-fit: cover;
  border-radius: 14px;
}
```

- Text side: `h2` gets `font-size` 36px (tries 40 → 34 → 36), color = dark blue (same as navbar), `line-height: 1.2`. Paragraph gets `margin-top: 12px` and a width cap of `60-70%` so the text stacks into short lines instead of running the full column; header capped at `70-75%`.
- `.blue-line` is global, not per-section: `height: 3px`, `width: 50px`, background light blue, **no** `margin: auto` (that is only on the navbar active underline), plus ~8-10px top/bottom margin.
- Button is an `<a>`, not a `<button>`: white background, blue text, `border: 2px solid <light blue>`, `padding: 9px 21px`, `font-weight: 600`, `border-radius` inherited from the showcase button it was copied from.

## Spacing & utility classes used by the stack

```css
/* global: one padding wrapper for the whole main content */
.container {
  max-width: 1500px;   /* walked 1800 → 1200 → 1400 → 1600 → 1500 */
  width: 100%;
  margin: auto;        /* centres the page */
  padding: 0 20px;
}

/* one-off vertical spacing between bands */
.m-2 { margin-top: 25px; }

.bg-blue   { background-color: <navbar dark blue>; }
.white-txt { color: #fff; }
```

- `.container` wraps main content only — deliberately **not** the nav and **not** the footer, because those bars must run edge to edge and the container would break the nav's flex layout.
- **Cascade gotcha he states explicitly:** `.bg-blue` and `.white-txt` must be written *after* the `.shark-info` block in the stylesheet. Because the video band reuses the copied shark-info classes, a utility declared higher up would be overridden and "that class wouldn't work." CSS goes in order.

## Per-section variations that matter

- **Band 1 (about):** baseline pattern, image first, has the button.
- **Band 2 (scuba):** image div moved after the text div (the flip); adds `.m-2`; no other structural change.
- **Band 3 (video):** same markup again, but `bg-blue` + `white-txt` on the band and header, button deleted, and a decorative play icon layered over the image.

```css
/* video band only */
.shark-info-image-container { position: relative; }

.play-icon {
  width: 90px;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
}
```

- `position: relative` on the parent does nothing visible by itself — it just establishes the containing block so the child can be absolute.
- `position: absolute` removes the icon "from the normal document flow" (that is why the huge icon stopped wrecking the layout the moment it was applied).
- `translate(-50%, -50%)` is what actually dead-centres it after the `top/left: 50%`.
- `z-index: 2` keeps the icon above the image.

## Mobile behaviour for the repeating sections

```css
@media (max-width: <existing breakpoint>) {
  .shark-info { flex-direction: column; }

  .shark-info-image-container { order: 1; }
  .shark-info-text            { order: 2; }

  .shark-info-image { height: 220px; width: 100%; }
  .shark-info-header { font-size: 32px; }
  .shark-info-p { width: 90%; }   /* desktop 60% → mobile 90% */
  .shark-info-header { width: 100%; }
}
```

- `flex-direction: column` stacks the row.
- `order` fixes the alternation on mobile: because band 2 has the image second in the DOM, it would appear last when stacked. `order: 1` / `order: 2` forces image-on-top, text-below for *both* bands without touching the HTML.
- Only `font-size` and `width` are re-declared in the media query; color and `line-height` are deliberately deleted from the mobile block so they inherit.
- He eyeballs tablet (768) and explicitly declines to add an iPad-specific media query.

## Introduction to CSS Grid

- Grid "pretty much does similar things" to flexbox: puts elements side by side, but is aimed at multiple items at once — photo galleries, card rows.
- **Core syntax he dictates:**

```css
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 20px;
```

- `repeat(3, 1fr)` = three items side by side.
- `1fr` = "we want them to all be the same equal size" — equal fractions of the row.
- `gap` is the same concept as flexbox `gap`: padding between items, "it's just called `gap`."
- **`display: grid` alone does nothing** — "that doesn't do anything because we have to tell them how many columns we want going across."
- His flexbox vs grid framing: "you can use flexbox to do pretty much anything that you can do with grid and vice versa. It's just that depending on how complicated the design is ... is what's really going to determine what you should use."
- **Why grid here:** one card in the mockup is bigger than the others; making one track 30% wider is one value in `grid-template-columns` instead of extra flex work. That time saving is his stated reason for choosing grid for this row.

## The card grid

Same section is `.home-links-grid`; it holds four cards — three identical `.home-card` and one `.blog-card`.

```css
.home-links-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 3fr;
  gap: 20px;
  margin-top: 30px;
}
```

- **Exact value: `1fr 1fr 1fr 3fr`** — four columns, the last one three shares wide. He describes the last card as "about 30% bigger"; arithmetically `3fr` against three `1fr` tracks is half the row, so treat "30%" as his shorthand, not the ratio.
- `gap: 20px` — "so they're spaced out and not right up against each other."
- `margin-top: 30px` because the section sat flush against the video band above.
- **Responsive is a single re-declaration of the same property**, no new grid syntax:

```css
@media (max-width: <breakpoint>) {
  .home-links-grid { grid-template-columns: 1fr; }
}
```

"All we have to do from here is do the `grid-template-columns` again and then this time just say `1fr` and they'll all stack ... `1fr` just means go one across and stack up instead of going three or four or five across." Mobile-only additions: `padding-bottom: 20px` on `.blog-card`, icon `width`/`height` 55px.

**Card internals — `.home-card`:**

```css
.home-card {
  position: relative;        /* for the absolute icon */
  background-color: #fff;
  border-radius: 14px;
  padding-bottom: 20px;
  box-shadow: <same value as shark-info-area>;
}

.home-card-img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 14px;
}

.home-card-icon {            /* circular badge overlapping the image */
  position: absolute;
  top: 125px;
  left: -20px;               /* tuned down from 15px to -5px to -20px */
  width: 70px;
  height: 60px;
}

.home-card-header {
  color: <dark blue>;
  font-size: 24px;
  margin-top: 15px;
  margin-right: 15px;
  /* margin-left: 75px was removed once the icon moved over the image */
}

.home-card-p {
  font-size: 15px;
  padding: 10px 18px 0;
}

.home-card-link {
  display: inline-block;
  color: <light blue>;
  font-weight: 600;          /* "bold" */
  margin: 12px 18px 0;       /* matches the p so they line up */
}
```

- The icon is redundant markup-wise on top of the photo: `top: 125px` puts it just past the 150px image edge zone; he keeps nudging `left` negative to sit it on the card's outer corner.
- `display: inline-block` on the link is called out as the fix for "make it actually listen to what I just wanted it to do" (margins ignored on inline elements).
- Header and paragraph must share the same horizontal padding so the text lines align — he deletes a stray `margin-left: 75px` for exactly this reason.

**Card internals — `.blog-card`** (differs: background image, no separate `<img>`):

```css
.blog-card {
  position: relative;
  background: url(...) no-repeat center;
  height: 150px;             /* matches the other cards' image height */
  border-radius: 14px;
}

.blog-card-content { padding: 30px 35px; }   /* was 30px top / 40px left */

.blog-card-header {
  color: #fff;
  font-size: 28px;
  max-width: 320px;          /* instead of a fixed % */
  line-height: 1.2;
}

.blog-card-link {
  display: inline-block;
  background-color: #fff;
  color: <blue>;
  border-radius: 14px;
  padding: 10px 20px;
  margin-top: 16px;
}
```

- His debug trail on this card: an inherited `height` was stretching the card and needed deleting; header `width: 100%` / `width: 40%` were replaced by `max-width: 320px` so the text wraps but does not run forever on wide screens; padding was pulled to `30px 35px`; `padding-top: 40px` later pushed the text down.

## Gotchas — grids and repeating sections

- Removing the HTML `height`/`width` attributes from an image makes it render at natural size — "like 10,000 pixels" — and breaks the page until CSS sizing is added.
- Flexbox row + a pixel-width image stretched the layout; switching the image to `width: 100%` inside a `flex: 1` parent plus `object-fit: cover` fixed the distortion.
- `display: grid` without `grid-template-columns` is a no-op.
- Utility classes that must beat earlier rules have to be declared *later* in the file (the `.bg-blue` case).
- Semicolons are load-bearing ("one mistake will actually break your whole CSS page").
- One mis-nested card had to be moved into the correct `.video-section` wrapper — he flags it as his own mistake, not a CSS rule.
- Pixel-perfection is not the goal here: no Figma file, "we're just eyeballing stuff."

**Styling each page.** Footer, about, blog and contact — mostly the reusable kit copied across with the class names swapped.

## The reusable styling kit

| Purpose | Values he uses |
|---|---|
| radius: every section/card/image | `14px` |
| radius: buttons / form inputs | `6px` / `7px` |
| section padding | `25px 30px 30px`, `45px 40px`, `30px 40px` |
| card padding | `28px 30px`, `18px` |
| section separation | `margin-top: 25px / 30px / 35px` |
| icon sizes | `45px`, `42px`, `48px`, `120px 100px` |
| paragraph max-widths | `220px`, `400px`, `500px`, `550px` |
| header sizes | `18px`, `20px`, `28px`, `30px`, `32px` |
| breakpoint | `768px and below` (+ one `700px` query) |

```css
/* the shape of every box on this site */
border-radius: 14px;
background-color: white;      /* card sitting on the gray body */
margin-top: 30px;
padding: 25px 30px 30px;

/* every header he styles */
color: <dark blue>;
font-size: 28px;              /* 28–32 depending on section */
line-height: 1.2;
```

Centering, used everywhere: block → `max-width: <n>px; margin: auto;` ("auto just means center when you're doing it with margin"); inline div under a header → `margin: 8px auto 20px` (`.blue-line`); text → `text-align: center` on the parent; one-off element → wrap in a div and `text-align: center` it ("a little hack").

Grid vs flexbox, his stated rule: **grid** for page-level layout and equal columns (`repeat(4, 1fr)`), **flexbox** for things inside one container (`display: flex; align-items: center; gap: 16px`). `gap` works on both and is "basically just padding."

Colors (hex only where given): `#d5e1eb` mission dividers · `#cbd5e1` form input border ("CBD 5E1") · `#0076dc` button hover (audio garbled) · dark blue for all headers/footer/buttons · off-gray for `.our-mission` and the blog/contact body · `rgb(2,44,88)` learn-more gradient.

Photo-section pattern, alpha being the one readability dial:

```css
background-image: linear-gradient(rgba(...,0.65), rgba(...,0.65)), url(img.png);
background-size: cover;  background-position: center;
```

Showcase default is `0.35`; about learn-more and contact mobile go to `0.65`. Box shadow is never written from scratch ("I don't ever do box shadow from scratch... too much of a pain") — copied from homepage `.shark-info` into the form card and sidebar card. Utilities reused: `.container`, `.blue-line`, `.m-2` (`margin-top: 25px`), `.showcase`, `.showcase-btn`.

## Footer

Simplest of the four; he deliberately simplifies the mockup to solid blue + shark silhouette + copyright. No class on `<footer>` — selected by tag. Removed leftover `<br>`s, wrapped copyright in `<p class="footer-copyright">`.

```css
footer { padding: 10px 0; background-color: <dark blue>; text-align: center;
         color: white; font-size: 18px; margin-top: 25px; }
         /* padding 30→10; font-size 40→20→18; margin-top 40→20→reset 25 */
.footer-shark { width: 80px; }   /* from 40px */
```

## About page

Copied all of `index.html`, moved `active` from home to about, deleted the shark-video area and home-links grid. Everything else is four deltas.

**Showcase override by ID** — the pattern reused on blog and contact. Keep `class="showcase"` (keeps all layout), add an ID so only the image changes:

```css
#about-bg { background-image: linear-gradient(..., rgba(...,0.6)), url(img/about-showcase.png); }
@media (max-width: 768px) {
  #about-bg { background-image: ... url(img/about-shark.png); }  /* central crop */
}
@media (max-width: 700px) {
  #about-bg { display: flex; align-items: center; justify-content: center; }
}
```

Hero button removed — about is text only. Darkening dial tried `0.7`, settled `0.6`. He first centered on all mobile widths, disliked it on iPad mini, so isolated the centering to `700px`. `body.about-body { background-color: white; }` contradicts the mockup but he keeps it.

**All-about-sharks** (image left, text right; homepage markup, class renamed): removed `height: 260px` from the image — that fixed height was stretching it ("super stretched"); renamed `shark-info` → `about-shark-info` and **deleted `box-shadow`** so it doesn't pop off white; reused `shark-info-btn` with new text and `&rarr;`; `@media (max-width: 768px) { .about-shark-info { flex-direction: column; } }`.

**Our mission** (4 boxes, hairline dividers). HTML: `section.our-mission` → `h2.mission-header` → `.blue-line` → `div.mission-boxes` → 4 × `div.mission-box` (`img`, `h3.mission-box-header`, `p.mission-p`).

```css
.our-mission { background-color: <off gray>; margin-top: 30px;
               padding: 25px 30px 30px; border-radius: 14px; }
.mission-header, .mission-box-header { color: <dark blue>; }
.mission-header { font-size: 30px; text-align: center; }
.our-mission .blue-line { margin: 8px auto 20px; }   /* scoped to this section only */
.mission-boxes { display: grid; grid-template-columns: repeat(4, 1fr); }
.mission-box   { text-align: center; padding: 10px 30px; }
.mission-box:not(:first-child) { border-left: 2px solid #d5e1eb; }  /* 1px too thin */
.mission-box img { width: 45px; height: 45px;                       /* 55px blurred */
                   object-fit: contain; margin-bottom: 10px; }      /* tag select */
.mission-box-header { font-size: 20px; margin-bottom: 8px; }
.mission-p { font-size: 14px; max-width: 220px; margin: auto; }     /* no line-height */

@media (max-width: 768px) {
  .mission-boxes { grid-template-columns: repeat(2, 1fr); }
  .mission-box   { padding: 20px; }
  .mission-box:not(:first-child) { border-left: none; }
}
```

**Learn more / get involved** — photo band, content in the left corner. Button reuses `.shark-info-btn` with an **inline `style="border: none"`** to strip its border without touching the shared class.

```css
.learn-more {
  background-image: linear-gradient(rgba(2,44,88,0.65), rgba(2,44,88,0.65)),
                    url(img/learn-more-bg.png);
  background-size: cover; margin-top: 30px; padding: 45px 40px;
  min-height: 280px; border-radius: 14px; color: white;
  display: flex; align-items: flex-start; justify-content: center;
  flex-direction: column;
}
.learn-more-header { font-size: 32px; line-height: 1.2; }
.learn-more-p      { font-size: 16px; max-width: 550px; }
```

He justifies the flex lines: content sits in the corner by default anyway, but "it's a little bit more robust code."

## Blog page

Simplest page: showcase + three identical post previews + go-back button + footer. Copied `about.html`, deleted everything from `.our-mission` down to the footer, kept `.container`.

**Post card pattern** — the cards are the homepage `.shark-info` panel copied verbatim; he spots it live ("that looks really familiar, it's from the homepage"). Same white card, shadow, and image/heading/paragraph/button internals. Each gets the `m-2` utility for its top margin. No new card CSS was written.

```html
<section class="blog-preview m-2">   <!-- three of these -->
```

Arrow added to each read-more button as `&rarr;`; images `blog-image-one` / `-two` / `-three`. Mobile stacking is free — inherited from `.shark-info`'s rules. Removed `about-body` from `<body>` so it falls back to gray; gray + white cards is what makes the previews pop.

```css
#blog-bg { ...; padding-top: 55px; }    /* tried 40px; pushes text toward middle */
@media (max-width: 768px) { #blog-bg { padding: 30px 0; } }
```

Paragraph width set by inline style: `300px` → `500px` → `400px`. Go-back button copies `.showcase-btn` but is wrapped in `<div class="go-back-btn">` because that button carries its own left alignment:

```css
.go-back-btn { text-align: center; }
```

Plus `margin-top: 15px` extra. Known limitation, left deliberately: at iPad widths the showcase image doesn't fill the width and the cards leave whitespace — he refuses to fix it on camera and makes it the viewer exercise.

## Contact page & form

Copied `blog.html`, deleted everything between showcase-end and footer, moved `active` to contact.

```css
#contact-bg {
  background-image: linear-gradient(..., 0.35), url(img/contact-showcase.png);
  display: flex; align-items: center; justify-content: flex-start;
}
@media (max-width: 768px) {
  #contact-bg { padding-bottom: 30px; }   /* flex kept; overlay raised to 0.65 */
  #contact-p  { width: 85%; }             /* tried 90%, 80% */
}
```

`#contact-p` exists only because the `.showcase` class would otherwise win on mobile. Showcase paragraph desktop `max-width: 500px`. Overlay tried `0.45` → `0.35` on desktop.

**Two-column shell** — the one new layout idea in the chapter:

```css
.contact {
  display: grid;
  grid-template-columns: 1.65fr 1fr;   /* form ~65%, sidebar the rest */
  gap: 25px;
  align-items: stretch;
  margin-top: 35px;
}
@media (max-width: 768px) { .contact { grid-template-columns: 1fr; } }
```

**Form column**

```css
.form-container { background-color: white; border-radius: 14px;
                  padding: 28px 30px; box-shadow: <copied>; }
.message-header      { display: flex; align-items: center; gap: 16px; }
.send-message-icon   { width: 48px; height: 48px; }
.send-message-header { color: <dark blue>; font-size: 28px; line-height: 1.2; }
.message-p { font-size: 14px; max-width: 550px;
             margin-top: 8px; margin-left: 64px; }  /* aligns under header, not icon */

/* first two controls side by side, rest full width */
.contact-form { display: grid; grid-template-columns: repeat(2, 1fr);
                gap: 20px 18px; margin-top: 30px; }
.contact-form .form-control:nth-child(3),
.contact-form .form-control:nth-child(4),
.contact-form .form-control:nth-child(5) { grid-column: 1 / -1; }

.form-control { display: flex; flex-direction: column; }   /* label above input */
.form-control label { color: <dark blue>; font-size: 15px;
                      font-weight: 700; margin-bottom: 9px; }
.form-control input[type="text"],
.form-control textarea {
  width: 100%; border: 1px solid #cbd5e1; outline: none;
  border-radius: 7px; padding: 13px 15px;
}
.form-control input[type="text"] { height: 48px; }
.form-control textarea { min-height: 190px; resize: vertical; }
```

**Submit button** — the only hover/transition taught in these chapters:

```css
.form-submit-btn {
  align-self: flex-start;        /* don't stretch across the grid */
  background-color: <blue>; color: white; border: none;
  border-radius: 6px; padding: 12px 24px;
  font-size: 14px; font-weight: 600; cursor: pointer;
  transition: background-color 0.2s ease;
}
.form-submit-btn:hover { background-color: #0076dc; }
```

The pair must exist together: `transition` on the element, `:hover` changing the value.

**Sidebar card**

```css
.contact-sidebar-container { background-color: white; border-radius: 14px;
                             padding: 18px; box-shadow: <copied>; }
.contact-sidebar-image { width: 100%; height: 210px; display: block;
                         object-fit: cover; object-position: center;
                         border-radius: 14px; margin-bottom: 12px; }
                         /* width:100% becomes 100% of the grid column, so it shrinks */
.contact-sidebar-icon { width: 42px; height: 42px;    /* from 48px */
                        object-fit: contain; flex-shrink: 0; }
.sidebar-divider { padding: 14px 0; border-bottom: 1px dashed <light gray>; }
.sidebar-divider-header-container { display: flex; align-items: center; gap: 12px;
                                    row-gap: 0; flex-wrap: wrap; }
.contact-sidebar-header { color: <dark blue>; font-size: 18px;
                          width: calc(100% - 54px); }   /* forces the line to wrap */
#contact-blue-line { width: 40px; margin: -6px 0 0 54px; }  /* pull up + indent */
.sidebar-p { font-size: 13px; line-height: 1.4;
             margin-top: 7px; margin-left: 55px; }        /* clears the icon */

@media (max-width: 768px) {
  .contact-form { grid-template-columns: 1fr; gap: 18px; margin-top: 25px; }
  .message-p    { margin-left: 0; }
  .form-control textarea { min-height: 160px; }
}
```

The `calc()` + negative margin is the one hack he admits to: "we tricked the browser into thinking that the width was only a certain amount and then we pushed it over with margin."

**Stay connected** — footer-adjacent photo band, deliberately built from scratch. Button is an `<a>`, not `<input>`.

```css
.stay-connected {
  background-image: linear-gradient(...,0.65), url(img/stay-connected-showcase...);
  background-size: cover; padding: 30px 40px; border-radius: 14px; color: white;
  display: flex; align-items: center; gap: 25px; margin-top: 25px;
}
.stay-connected-icon           { width: 120px; height: 100px; }
.stay-connected-text-container { max-width: 550px; }
.stay-connected-header         { font-size: 28px; line-height: 1.2; }
.stay-connected p              { font-size: 16px; max-width: 500px; margin-top: 10px; }
.stay-connected-btn { display: inline-block; background-color: <blue>; color: white;
                      padding: 10px 20px; border-radius: 6px; margin-top: 18px;
                      font-size: 16px; font-weight: 600; cursor: pointer; }

@media (max-width: 768px) {
  .stay-connected { flex-direction: column; align-items: flex-start;
                    gap: 15px; padding: 25px 20px; }
  .stay-connected-icon   { width: 100px; height: 80px; }
  .stay-connected-header { font-size: 22px; }
  .stay-connected p      { font-size: 14px; }
  .stay-connected-btn    { padding: 10px 18px; }
}
```

Unlike `.form-submit-btn`, this button has no transition/hover.

## Gotchas — page styling

- **Container placement** — `.container` must be inside `<main>` *below* the showcase; putting it above wrecked the layout.
- **IDs beat classes for backgrounds** — without an ID the showcase reverts to the homepage image.
- **Never edit a shared class** — editing `.shark-info` for about would change the homepage; clone, rename, delete what you don't want.
- **Fixed image height stretches** — `height: 260px` on the reused image class caused squash/stretch.
- **Small icons blur when scaled up** — he downsizes instead (55→45px) and pairs with `object-fit: contain`.
- **Inputs are inline by default** — wrap every label+input in `div.form-control`.
- **Browsers draw a blue focus outline on inputs** — `outline: none`, "a very common thing when you're building forms."
- **Textarea shrinks to nothing when dragged** — `min-height` is what stops it (he demos commenting it out).
- **Scope shared utilities** — `.our-mission .blue-line`, not `.blue-line`.
- **`:not(:first-child)`** skips box one — "looks scary" but only means "style these, leave the first alone."
- **`align-self: flex-start`** stops the submit button stretching the grid; flex-start = left, flex-end = right.
- **Inline style is pragmatic** — `style="border: none"` on the learn-more button avoids touching a shared class.
- **Utility classes vs shared classes** — because blog copied `.shark-info`, editing it would hit the homepage; that's what `.m-2` is for.
- **Check margins you assumed you set** — stay-connected was flush because the `margin-top` was never actually added.
