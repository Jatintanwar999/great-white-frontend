# Interactive patterns — DOM, events, and accessible validation

JavaScript for a site with no framework. The organising principle: **one place to find things, one place to wire things, one place to do things.** If a function is defined above the listeners that call it, the file reads in execution order.

## 1. File organisation

Four numbered sections, always in this order. The comment headers are structural, not decoration — they are what lets you find the listener for a bug three months later.

```js
// 1. DOM REFERENCES
const form = document.getElementById("signup-form");
const nameInput = document.getElementById("name");
const emailInput = document.getElementById("email");
const successBanner = document.getElementById("success-banner");

// 2. STATE & CONSTANTS
const MIN_PASSWORD_LENGTH = 8;
const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// 3. EVENT LISTENERS
form.addEventListener("submit", handleSubmit);

// 4. HANDLERS & HELPERS
function handleSubmit(event) { /* ... */ }
```

Rules that make this work:

- **`const` for every cached reference.** A DOM reference is never reassigned. `let` appears only for a value that genuinely changes — a counter, an accumulator.
- **Pass a function reference, never a call.** `btn.addEventListener("click", handleAction)` — with no parentheses. `handleAction()` in that position invokes the function immediately and passes its return value (`undefined`) as the listener. The click then does nothing, silently.
- **`id` or `data-*` for JS hooks, `class` for CSS.** `document.querySelector(".btn-submit")` couples your script to a class name that a designer will rename. `[data-action="submit"]` is a hook that survives restyling.
- **Load with `defer`.** `<script src="app.js" defer></script>` in `<head>` runs after the document is parsed, so the elements exist when section 1 executes. A bare `<script>` at the end of `<body>` works too but puts the script's position in the markup, which is easy to break when the layout changes. Never use an inline `onclick="..."` attribute.
- **Never cache a reference inside a handler.** Re-querying on every click is slow and hides the moment where the DOM actually changed.

## 2. Input parsing and number safety

This is where most hand-written calculators break. Each step exists because of a specific failure.

`.value` is **always a string**, even on `<input type="number">`. The `type` only constrains what the browser lets the user type and what keyboard a phone shows — it does not change the type of the value.

### The four-step order

```js
function toNumber(rawValue) {
  const trimmed = rawValue.trim();        // 1
  if (trimmed === "") return null;        // 2
  const parsed = Number(trimmed);         // 3
  return Number.isFinite(parsed) ? parsed : null;  // 4
}
```

1. **`.trim()` first.** A field containing `"   "` is empty to a human and non-empty to `=== ""`. Without the trim, whitespace passes validation and the error message is wrong.
2. **Check for empty *before* `Number()`.** `Number("")` is `0`, and `Number.isFinite(0)` is `true`. Skip this and an empty field silently becomes a zero-value calculation — the classic "my tip calculator says the tip is $0.00 when I haven't typed anything".
3. **Convert once, store the result.** `Number(input.value)` three times in one handler means three live reads; the user can change the field between them.
4. **Reject `NaN` and `Infinity`.** `Number("abc")` is `NaN` and `NaN` propagates silently through every later calculation, arriving at `.textContent` as "NaN" in the UI. `Number.isFinite` catches both this and an overflowing input.

### Doing the maths

```js
function renderTotal() {
  const bill = toNumber(billInput.value);
  const tipPercent = toNumber(tipInput.value);

  if (bill === null || tipPercent === null) {
    showError("Enter a number in both fields.");
    return;
  }

  const tip = bill * (tipPercent / 100);
  const total = bill + tip;

  result.textContent = `$${total.toFixed(2)}`;
}
```

- **All arithmetic happens on `Number` values.** `"100" + 20` is `"10020"` because `+` on a string concatenates. Every other operator coerces, which is worse — it hides the bug for `*` and surfaced only for `+`.
- **`.toFixed(2)` at the very last step**, on the value being rendered. Rounding early and then calculating compounds the error. Rounding never happens on a value that feeds another calculation.
- **`.toFixed()` returns a string.** Don't call `.toFixed` and then do `+` on the result unless you have re-converted it.
- **Currency prefix belongs at render.** `$${amount.toFixed(2)}` — the prefix is presentation, not data. Storing `"$14.00"` means every later calculation needs to strip it again.

### Ranges and boundaries

Validate the value, not just its type. For a percentage: reject `< 0` and `> 100` explicitly rather than letting the maths produce a negative tip. Check `0` as a real value, not as falsy — `if (!percent)` rejects a legitimate 0% tip.

## 3. Custom form validation

### Markup contract

```html
<form id="signup-form" novalidate>
  <div class="form-control">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" autocomplete="email" required>
  </div>
  <p id="form-status" role="status" aria-live="polite"></p>
  <button type="submit">Create account</button>
</form>
```

- **Keep `type="email"` and `type="password"`.** Downgrading to `type="text"` to dodge the browser's validation also removes the `@` key from the mobile keyboard and the password masking. That is a real loss to real users.
- **`novalidate` on the form** turns off the browser's own bubble so yours can run instead. This is how you keep the semantic types and still control the presentation.
- **`role="status"` + `aria-live="polite"`** on the status container announces success without interrupting. Use `role="alert"` (assertive) for errors that appear on submit.
- **Every input inside a `.form-control` wrapper.** The wrapper is what the error message is appended to, so the message lands adjacent to its field and moves with it.

### Submit handler

```js
function handleSubmit(event) {
  event.preventDefault();          // line 1, always
  clearErrors();                   // reset before validating

  const email = emailInput.value.trim();

  if (email === "") {
    showError(emailInput, "Email is required.");
    return;
  }

  if (!EMAIL_PATTERN.test(email)) {
    showError(emailInput, "Enter a valid email address.");
    return;
  }

  // valid
  form.reset();
  formStatus.textContent = "Account created.";
}
```

- **Listen for `submit` on the `<form>`, not `click` on the button.** A click handler misses Enter-to-submit and any programmatic submit. `submit` fires for all of them.
- **`e.preventDefault()` on line one.** Otherwise the page navigates and the user sees a reload with no feedback, and any error you render is destroyed before it paints.
- **`clearErrors()` before validating.** Removing `.error-message` nodes and `.is-invalid` classes on every submit is what stops errors stacking when the user submits twice.
- **Return early on the first error.** Validating everything and rendering all messages at once is also defensible, but pick one — mixing the two produces a form that shows one error sometimes and four others the next time.

### Error rendering

```js
function showError(input, message) {
  input.classList.add("is-invalid");
  input.setAttribute("aria-invalid", "true");

  const field = input.closest(".form-control");
  const error = document.createElement("p");
  error.className = "error-message";
  error.setAttribute("role", "alert");
  error.textContent = message;
  field.appendChild(error);
}

function clearErrors() {
  document.querySelectorAll(".error-message").forEach((node) => node.remove());
  document.querySelectorAll(".is-invalid").forEach((input) => {
    input.classList.remove("is-invalid");
    input.removeAttribute("aria-invalid");
  });
}
```

- **Toggle a class, never touch `element.style`.** `input.style.borderColor = "red"` writes an inline style that outranks every stylesheet rule and has no way to be undone except by writing the original value back. `.is-invalid` is one line of CSS and reversible.
- **`aria-invalid="true"`** is what tells a screen reader the field's state. A red border communicates nothing to a non-visual user.
- **`role="alert"` on the message** announces it when it is inserted. Without it, the message is added to the DOM and nobody is told.
- **No `alert()`.** A browser dialog blocks the page, cannot be styled, is dismissed before it's read, and does not appear in the document at all for assistive tech to find later.
- **Success goes in a banner**, `role="status"`, in the page. Same reasoning.

### Password checks

```js
function validatePasswords(password) {
  if (password.length < MIN_PASSWORD_LENGTH) {
    showError(passwordInput, `Use at least ${MIN_PASSWORD_LENGTH} characters.`);
    return false;
  }

  if (password !== confirmInput.value) {
    showError(confirmInput, "Passwords do not match.");
    return false;
  }

  return true;
}
```

Compare the confirm field against the password field's live value, not against the trimmed one, unless you trim both. A trailing space typed into one but not the other is a real mismatch the user cannot see.

## 4. Accessible mobile navigation

The checkbox hack works but is invisible to assistive technology: a hidden `<input type="checkbox">` has no accessible name, and `:checked` exposes no state to a screen reader. Use a real button.

```html
<header class="site-header">
  <div class="container header-inner">
    <a class="logo" href="index.html">Studio</a>

    <button class="nav-toggle" type="button"
            aria-expanded="false"
            aria-controls="primary-nav"
            aria-label="Open menu">
      <span class="nav-toggle-bar"></span>
      <span class="nav-toggle-bar"></span>
      <span class="nav-toggle-bar"></span>
    </button>

    <nav id="primary-nav" class="site-nav">
      <ul>
        <li><a href="index.html" aria-current="page" class="active">Home</a></li>
        <li><a href="about.html">About</a></li>
      </ul>
    </nav>
  </div>
</header>
```

```js
const navToggle = document.querySelector(".nav-toggle");
const primaryNav = document.getElementById("primary-nav");

navToggle.addEventListener("click", () => {
  const isOpen = navToggle.getAttribute("aria-expanded") === "true";
  navToggle.setAttribute("aria-expanded", String(!isOpen));
  navToggle.setAttribute("aria-label", isOpen ? "Open menu" : "Close menu");
  primaryNav.classList.toggle("is-open");
  document.body.classList.toggle("nav-open", !isOpen);
});
```

- **`aria-expanded` is the state**, not a class. Update it on every toggle — assistive tech reads the attribute, and `aria-controls` tells it which element the button governs.
- **The hamburger is three `<span>`s styled in CSS**, not the `&#9776;` entity. Three spans can be animated into an X; a glyph cannot, and a glyph also has no accessible name of its own.
- **`aria-label` changes with state** so the button announces "Close menu" when open. The visible bars carry no text.
- **`type="button"`** — inside a form the default is `submit`, which would submit the form when the user meant to open a menu.
- **Lock body scroll when open** via `.nav-open`, or the page scrolls behind the panel.

The `is-open` class drives the CSS. `aria-expanded` drives the accessibility tree. Both are updated from the same handler; neither is derived from the other, so neither can drift.

## 5. Debounce user-typed input

For live search, live validation, or anything listening to `input`:

```js
let debounceTimer;

searchInput.addEventListener("input", () => {
  clearTimeout(debounceTimer);
  debounceTimer = setTimeout(runSearch, 250);
});
```

`input` fires on every keystroke. Running the work directly means a filter per character — fine on ten items, visibly janky on a thousand. 250ms is long enough to skip intermediate keystrokes and short enough to feel instant.

## 6. What not to do

| Don't | Why |
|---|---|
| `document.getElementById` inside a `for` loop | Re-queries the DOM every iteration; cache once above the loop |
| `innerHTML = userInput` | Injects markup from user text — an XSS hole and a broken layout in one |
| `onclick="doThing()"` attribute | Inline handler, unreachable from the script file, blocked by strict CSP |
| `var` | Function-scoped and hoisted; `const`/`let` remove the whole class of bug |
| `==` | Coerces; `"0" == false` is `true`. Use `===` |
| `setTimeout(tick, 0)` as a race fix | Signals an ordering bug you have not found — fix the order |
| `try { } catch { }` with an empty catch | Swallows the error and the cause with it |
