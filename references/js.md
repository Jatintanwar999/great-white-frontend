# JavaScript — reference

Part 3 of the [Frontend Web Development Full Course](../SKILL.md). Covers what JavaScript does, script tags, devtools, variables, `getElementById`, the DOM, functions, event listeners, data types, `.value` / `.trim()`, arithmetic, `.textContent`, string concatenation, `.toFixed`, conditionals, validation, and the two complete builds: the tip calculator and the custom form validation form.

**Video:** 8:04:50 – 11:47:19

## What JavaScript does

- "The language of the web." The programming language built specifically to work on websites.
- It **makes websites interactive** — buttons, menus, forms, and responses to user behaviour (hover, mouse clicks, mouse movement).
- The house analogy: **HTML** = structure/foundation, **CSS** = walls and paint, **JavaScript** = electricity — it powers the site and makes everything work. "HTML builds it, CSS styles it, JavaScript makes everything work."
- Examples he shows: a W3Schools button that displays the date/time on click (a *click event*), a site that swaps a random photo on mouse-move, Google Maps (canvas: drag, zoom in/out), and a keyboard/mouse-driven portfolio site.

---

## Adding JavaScript: `<script>` tag vs external `.js` file

Two ways. Both were demonstrated inside an `index.html`, and the tag was placed **inside `<body>`**.

**Option 1 — inline in a `<script>` tag**

```html
<script>
  console.log("Hello world");
</script>
```

- Open and close the tag, write JS between them. Confirmed by the console showing the message with `index.html` and the line number.
- He still does this as a working developer when a project needs only a small amount of JS ("10, 20, 30 lines").

**Option 2 — external file (recommended)**

Create the file (he names it `app.js`), then point the tag at it with `src`:

```html
<script src="app.js"></script>
```

- The `src` attribute = source: "connect to my `app.js` file."
- Leave the tag otherwise empty/closed — no code goes between `<script src="app.js">` and `</script>`.
- Why he prefers it: "the better, cleaner way… keeps your JavaScript separate from everything, easier to organize." He uses external files for most of the course.

Connection test he uses: put `alert("JS connected")` in the external file, save, reload — a pop-up means the link works. Then delete it.

```js
alert("JS connected");
```

- `alert` is another small built-in: it shows a pop-up message.

---

## DevTools console

**Opening it:** right-click the page → **Inspect** → click the **Console** tab. (No keyboard shortcut is given in this chapter.) Dev Tools opens on Elements first; "click the console, this is where JavaScript lives."

**What it's for**

- Run code directly in the browser and test whether features work *before* pushing them live.
- See **why** the page/app is broken: error messages that name the file and line.
- `debug` is "just a nerd word for fix your code."

**`console.log`**

- One of JavaScript's built-in functions — prints a message out to the console.
- "In real life you're never really just going to print out messages… this is really just a teaching thing."
- Where the message came from is printed too (`index.html`, line 12 / `app.js` line 3), so you can trace it.

**Reading errors**

- Typing nonsense into the file produces, in the console:
  - `Uncaught ReferenceError: <the nonsense> is not defined`
  - plus the source location, e.g. `app.js 3` = line 3.
- So the console tells you both *what* is wrong and *which line*.

**Running code live in the prompt**

- Click into the console and type: math works, `true`/`false` (booleans) evaluate, variables can be tested — it prints the result immediately. Typing a word that isn't defined returns "not defined".
- Habit he recommends: keep the live page open **and** the console open side by side while building, so you see errors and test code in real time.

**Real-world use #1 — verifying a selection**

Once elements are being selected, log the variable holding the element to confirm you grabbed the right node:

```js
console.log(billInput);
```

The console echoes the actual `<input>` element with its id. Delete the log once confirmed.

---

## Variables — `let` vs `const`

- A variable = a way of **saving data** so you can reuse it instead of retyping the value. Present in every programming language; a core concept.
- "Declare" = "a nerd word for saying *to make a variable happen*."
- In JavaScript there are **two ways to declare**: `let` and `const`. (`var` is never mentioned in this chapter.)
- Values can be numbers, strings (text — anything in quotation marks: a sentence, a name, a `$` sign), or other data types covered later.

```js
let tipPercentage = 15;
tipPercentage = 20;      // OK — reassigned
```

```js
const currencySymbol = "$";
currencySymbol = 5;      // ERROR
```

**The rule he gives**

| Keyword | Meaning | Reassign later? |
|---|---|---|
| `let` | can be assigned a new value later | yes — "reassigning the variable" |
| `const` | constant — does not change | no |

- Trying to reassign a `const` throws in the console: **"Assignment to constant variable"** with the line number. "It's already black. You cannot change the value."
- **Best practice: use `const` as much as possible.** Constantly reassigning the same `let` name gets confusing and "can also break your code." Use `let` only when the value is definitely going to change later.

**Naming**

- Names are made up by you; they should be **descriptive** of what is stored (same as with CSS classes and ids).
- Multi-word names use **camelCase**: first word lowercase, each following word capitalised (`tipPercentage`, `mainHeader`, `greetUser`). Underscores or all-lowercase work but camelCase is "universally understood."

**Syntax details**

- Assignment shape: `let name = value;`
- Semicolons at the end of each line are **not required** in JavaScript, but he calls them best practice — "this line of code ends here," and other languages do require them.
- Comments: `// single line` and `/* multi-line */` (same as CSS).

**Demo he runs** (`name` = "Nick" → logged, reassigned to "Bob" → logged as Bob; `const faveColor = "black"` logs fine, then reassigning to "green" errors).

---

## Selecting DOM elements — `getElementById`

- In CSS you select by id (`#`) or class (`.`) to style. JavaScript selects the same way, to *manipulate* — and he will use **ids** for JS throughout, keeping IDs for JS and classes for CSS.
- `document` = the web page (the "programming nerd name" for it).
- The dot means "and": `document` **and** `getElementById`.

**Raw syntax**

```js
document.getElementById("main-header");
```

- The id goes in **parentheses and quotes**, exactly as it appears in the HTML.

**What it returns**

- The element itself. Logged, the console prints the node (e.g. the `<h1>` with `id="main-header"`), so you can see you have the right element.

**How it's actually used** — store the element in a `const`:

```js
const mainHeader = document.getElementById("main-header");
```

- Now the variable *is* the element, and you can act on it whenever needed:

```js
mainHeader.style.color = "red";
```

That turned the heading red via JavaScript, not CSS — his "teaser" of manipulation.

- This is "like the basis of all programming": save something to a variable, then use the variable later to change the page.
- Other selectors (class name, element name) exist and come later in the course; `getElementById` is "the simple, newbie-friendly way."

**Verifying in the calculator project** — after each selection, `console.log` the variable and check the console shows the element with the expected id, then delete the log.

---

## The DOM (Document Object Model)

- The DOM = **Document Object Model**; "the page," in JS conversation.
- The browser turns your HTML into a **tree** that JavaScript can read and change behind the scenes, which is what makes the page interactive.
- How it builds:
  1. Browser loads and reads your HTML.
  2. It builds a model/tree of the document: the `document` (the page) → `<html>` → `<body>` → every element inside (`<h1>`, inputs, buttons, …).
  3. JavaScript can now see each element and interact with it — read it, change it.
- "The browser's live object representation of your HTML" — a digital model of your HTML.
- **"Traverse the DOM"** = an "overly complicated way of saying know how to select elements and interact with and change them with JavaScript." Nothing more.

---

## Functions & calling functions

- A function is a **reusable block of code** you can run whenever you need it, without rewriting it — the same idea as saving data in a variable, but saving *instructions*.

**Anatomy (as he draws it)**

```js
function greetUser() {
  console.log("Hello");
}
```

- `function` — the keyword; tells JS a custom function is being created.
- Name — made up by you, **camelCase**, descriptive of what it does (`greetUser`, with a capital `U`).
- `()` — parentheses after the name.
- `{ }` — curly braces; the code/instructions go **between** them.

**Calling it**

```js
greetUser();
```

- The function **will not run until it is called**. Written and saved, it "just sits there dormant" — nothing appears in the console.
- Calling = the function name + parentheses + semicolon, placed outside (below) the declaration. That fires the code.
- Called multiple times → it runs multiple times (he demonstrates running it five times).

**Second example**

```js
function countUp() {
  console.log("1, 2, 3, 4, 5");
}
countUp();
```

**Not covered in this chapter:** parameters/arguments and `return` are not explained here — the parentheses are described only as `()`. (The task sheet should treat those as coming later; he does state that functions get more complicated once they're connected to buttons and user behaviour.)

**Why it matters for the calculator**

- A function is exactly how the tip calculation will be packaged: "for sure, when we want to actually calculate the tip."
- Wired up in `app.js` as a stub, then called:

```js
// functions
function calculateTip() {
  console.log("Calculator is running");
}

calculateTip();
```

- Before `calculateTip();` exists, the console stays empty; after adding it, "Calculator is running" prints. This is the same forget-to-call gotcha, shown inside the project.

---

## Calculator UI — the concrete structure

Project folder `tip calculator` → `index.html`, `app.js`, `style.css`. Boilerplate first, `<title>Tip Calculator</title>`, Live Server to view. Element ids below are the ones later chapters rely on.

**Markup as dictated**

```html
<main class="calculator-section">
  <div class="calculator-card">
    <h1 class="calculator-heading">Tip Calculator</h1>
    <p class="calculator-subheading">Enter your bill and choose the tip percentage.</p>

    <div class="calculator-inputs-container">
      <div class="input-group">
        <label class="input-label" for="bill-amount">Bill amount</label>
        <div class="input-container">
          <span class="input-symbol">$</span>
          <input
            type="number"
            class="calculator-input"
            id="bill-amount"
            min="0"
            step="0.01"
            placeholder="0.00"
          />
        </div>
      </div>

      <div class="input-group">
        <label class="input-label" for="tip-percentage">Tip percentage</label>
        <div class="input-container">
          <input
            type="number"
            class="calculator-input percentage-input"
            id="tip-percentage"
            min="0"
            max="100"
            placeholder="20"
          />
          <span class="input-symbol">%</span>
        </div>
      </div>
    </div>

    <p class="error-message" id="error-message"></p>

    <button class="calculate-btn" id="calculate-button">Calculate tip</button>

    <div class="results-container">
      <div class="result">
        <p class="result-label">Tip amount</p>
        <p class="result-amount" id="tip-amount">0.00</p>
      </div>
      <div class="result-divider"></div>
      <div class="result">
        <p class="result-label">Total bill</p>
        <p class="result-amount" id="total-bill">0.00</p>
      </div>
    </div>
  </div>
</main>

<script src="app.js"></script>
```

**Attribute notes**

- Bill input: `type="number"` (accepts numbers only), `min="0"`, `step="0.01"` (allows cents — "we want to be able to put decimal points in here"), `placeholder="0.00"`.
- Tip input: `type="number"`, `min="0"`, `max="100"` (100% is the ceiling), **no** `step`, `placeholder="20"` (20% being the usual tip).
- Extra class `percentage-input` on the tip input only, for its own styling.
- `$` symbol sits **before** the bill input; `%` symbol sits **after** the tip input (classes it apart on screen).
- The empty `<p id="error-message">` is deliberately blank — JS will make it appear "out of thin air" only when needed.
- The results block mirrors the mockup: two `.result` divs, each a label + amount, separated by an empty `.result-divider` div.

**`app.js` — all six element handles, in page order**

```js
const billInput = document.getElementById("bill-amount");
const tipPercentageInput = document.getElementById("tip-percentage");
const calculateBtn = document.getElementById("calculate-button");
const errorMessageElement = document.getElementById("error-message");
const tipAmountElement = document.getElementById("tip-amount");
const totalBillElement = document.getElementById("total-bill");
```

- All `const` — "these values are going to remain the same… we're not going to use `let`."
- Comment above the block: `// DOM variables`. Comment above the function: `// functions`.
- His stated workflow: select everything needed up front, store each in a labelled variable, verify with `console.log`, then build features.

**IDs vs classes (his convention)**

- Ids = for JavaScript selection. Classes = for CSS styling only. "That's not something you have to do, that's just my preference."

**CSS (`style.css`) — only the parts that affect layout/behaviour**

- Linked in `<head>` above `<title>`: `<link rel="stylesheet" href="style.css" />`.
- Reset: `* { margin: 0; padding: 0; box-sizing: border-box; }`
- `.calculator-section`: `min-height: 100vh` + `display: flex` / `align-items: center` / `justify-content: center` — the centring trick. `.calculator-card`: `width: 100%`, `max-width: 520px`, `padding: 3rem`, `border-radius: 12px`.
- `.input-container`: `display: flex` (symbol and input side by side), border + `overflow: hidden`; `:focus-within` changes border colour, adds box-shadow.
- `.calculator-input`: `width: 100%`, `border: none`, `outline: none`, `font-family: inherit`. `.percentage-input`: `text-align: right` ("kitty corner," so the two fields are distinguishable).
- `.result`: `width: 45%` each (not 50/50, to leave side spacing). Button hover: `transition: all .2s ease-in` + `:hover { opacity: .9 }`.
- Media query `@media screen and (max-width: 500px)`: card padding `2rem 1.2rem`, heading `30px`, result amount `24px`. If it works at 320px it works everywhere.
- Rem aside: `1rem ≈ 16px`; rem used throughout instead of px.
- Background/tint palette: page `#f7f6f3`, text `#102238`, accent teal `#078f83`.

---

## Gotchas — JavaScript fundamentals

- **A function does nothing until you call it.** Written + saved ≠ run. This is the most repeated warning in the chapter.
- **Calling more than once runs it more than once** — "as many times as you call a function, it's going to keep running." Normally you call it once.
- **Wrong or mis-cased id** → `getElementById` grabs nothing; the element is never found, so nothing works later. Guard against it by copy-pasting ids from the HTML rather than retyping — "so you don't have a typo."
- **Copy-paste IDs go stale.** He duplicated the results markup and accidentally shipped `id="tip-amount"` twice; the total bill needed `id="total-bill"`. He caught it while writing the selectors.
- **Reassigning a `const`** throws "Assignment to constant variable" — check the console line number.
- **Not-defined errors** name the exact file and line; read the console before touching code.
- **Leaving out semicolons** is legal in JS but not portable to other languages — get the habit.
- **Pure white background** — "you almost never want a pure white or off-white background"; he sets `#f7f6f3` with text `#102238`.
- **Don't skip HTML/CSS to "get to the JS."** He builds the markup by hand rather than pulling in Bootstrap/Tailwind, because "you need to have a good foundational understanding of HTML and CSS to really know what JavaScript is doing."
- **Selector scope in CSS:** `.calculator-input` is styled, but `.input-container` (the wrapper holding symbol + input) is what draws the border and gets `:focus-within` — styling the input alone won't move the symbol.

---

**Logic, input and output.** Events, types, arithmetic and on-screen output — the rest of the tip calculator.

## Events & event listeners

- Definition (his words, compressed): "events and event listeners run a function when something happens in the browser."
- An **event** is anything the user does on the page. Named examples: a button click, clicking somewhere on the page, hovering over something, typing on the keyboard, hitting Escape, repositioning the cursor.
- Three-step recipe he drills:
  1. Choose the HTML element to listen to (already saved in a variable).
  2. Name the event to listen for.
  3. Name the function to run when it fires.
- Exact syntax he dictates — element first, then `.addEventListener`, then event name in quotes, comma, then the function **by name, with no parentheses**:

```js
calculateBtn.addEventListener("click", calculateTip);
```

- No quotes around the function name: passing `calculateTip` hands over the function; `calculateTip()` would call it immediately.
- The callback is a named function declared elsewhere (`function calculateTip() { ... }`), not an inline arrow. He writes the listener first and the function second, and notes most people do function-then-listener — either order works.
- Building the listener before the function exists produces `Uncaught ReferenceError: showMessage is not defined` — he treats that as normal, expected feedback, not a mistake.
- Standalone demo of the pattern (`demoButton` / `showMessage` / "the button was clicked"), then wired into the real app by deleting the direct `calculateTip()` call so the function only fires on click.
- Order he uses inside `app.js`: DOM variables → event listeners → functions, each block under a comment.
- Event names he names as examples: `click` (the one used throughout), hover, keyboard/escape, cursor move. `submit` is not used in this calculator.
- Event object: not covered in these chapters. In the later bonus form project he shows `e.preventDefault()` on a submit handler and warns that if you rename the `event` parameter to `e`, you must rename it in the body too or it stops working.

## Data types: string, number, boolean

- **String** = anything between quotes. "Basically means text." Even `"100"` is text, not a number.
- **Number** = typed bare, no quotes: `100`, `12.5`, `20`.
- **Boolean** = `true` / `false`, nothing else. `typeof` reports it as `"boolean"`.
- `typeof` is the inspector — `console.log(typeof billAmount)` prints `"string"`.

```js
const billAmount = "100";   // string
const tipAmount  = 20;      // number
console.log(typeof billAmount); // "string"
```

- Console colouring is a free type readout: strings print black, numbers print blue (his browser).
- `"2" + 2` style math is the trap: adding a string and a number **concatenates**, it does not add.

```js
console.log(billAmount + tipAmount); // "10020" — a string
console.log(5 + 5);                  // 10 — a number
```

- His mnemonic: **"strings always win the fight"** — mix a string into an operation and the number gets turned into a string.

## Type conversion with `Number()`

- The only conversion function he uses in these chapters. No `parseFloat`, no `parseInt`, no `String()`, no unary `+`, no template literals.
- Syntax: wrap the value — `Number(billAmount)` — and it comes back a number, even if it started as text.

```js
const convertedBill = Number(billAmount);
console.log(typeof convertedBill); // "number"
```

- Apply it per-value, not once at the end: both operands must be numbers before arithmetic.
- Why form input needs it: **`input.value` always returns a string**, even on `<input type="number">`. He proves it with `typeof` returning `"string"`, then re-proves the fix by seeing the console colour flip to blue.
- `Number("")` yields `0`; typing letters into a `type="number"` field yields `0` rather than `NaN`.
- Once converted, cache it in its own `const` so you do not re-wrap the same value every log line.

## Reading input: `.value`

- `.value` is the read of what the user actually typed into an input.

```js
const billInput = document.getElementById("bill-amount");
const billAmount = billInput.value;   // string
```

- Declared inside the handler function: variables created inside a function belong to that function only — a `billAmount` inside `calculateTip()` is unrelated to any `billAmount` outside it.
- Read fresh on every click; the input is re-read each time the listener fires, so stale values are not an issue.
- Because it is a string, the next line is always `Number(...)`.

```js
const billAmount = Number(billInput.value);
const tipPercentage = Number(tipPercentageInput.value);
```

## `.trim()`

- What it does: **"removes any white space in inputs and then still submits it"** — leading/trailing spaces from someone mashing the space bar before typing their name.
- He introduces it in the later form-validation lesson, not in the tip calculator, and calls it **best practice on `.value` when you are checking inputs**.
- Applied by chaining onto the value read, then converting:

```js
const name = nameInput.value.trim();
```

- Why it matters there: an input containing only spaces is truthy as a raw string but empty after `.trim()`, so the empty check has to run on the trimmed value.
- Not used in the tip calculator, whose only inputs are `type="number"`.

## Arithmetic & the tip formula

- Operators: `+` add, `-` subtract, `*` multiply, `/` divide. "The stuff we all learned in elementary school."
- The formula, in his words: multiply the bill by the tip percentage, divide by 100, then add that tip back onto the original bill.

```js
const tipAmount = billAmount * tipPercentage / 100;
const totalBill = billAmount + tipAmount;
```

- Worked check in the sandbox: bill 55, tip 20 → `55 * 20 / 100` → 11. Bill 100 at 20% → 20; total 120.
- No `Math.` calls, no rounding at this stage.
- Build order inside `calculateTip()`, step by step:
  1. `const billAmount = Number(billInput.value);`
  2. `const tipPercentage = Number(tipPercentageInput.value);`
  3. `const tipAmount = billAmount * tipPercentage / 100;`
  4. `const totalBill = billAmount + tipAmount;`
  5. temporarily `console.log` both, then swap for `.textContent`.
- Rule he repeats: get the operands to numbers **before** the math. Converted numbers give `100 + 20 = 120`; an unconverted string gives `"10020"`.

## Updating the UI: `.textContent`

- Two directions:
  - **Read** — `messageEl.textContent` returns the text currently inside the element.
  - **Write** — assign to it to replace what is on the page.
- Exact shape:

```js
tipAmountElement.textContent = tipAmount;
totalBillElement.textContent = totalBill;
```

- Gotcha he demonstrates: it **replaces** the existing content, it does not append. The paragraph's static "this is my static message" is gone once `.textContent` is assigned — only the new text shows.
- It also replaces the element's child markup rather than merging with it, which is why the tip and total elements are `<p>` shells holding only the number.
- Static vs dynamic (his own definition, worth keeping): static = an HTML/CSS page whose content is typed by the developer and never changes; dynamic = content JavaScript rewrites on the fly.
- In the calculator, `.textContent` is the final step — replace the temporary `console.log(tipAmount)` / `console.log(totalBill)` with the two assignments and the results appear in the results cards.

## String concatenation

- Concatenation = joining a string to other text/values. `+` means **add** when both sides are numbers, and **join** when either side is a string.
- His gloss on `+`: it also reads as "and" — "add this onto it".
- Spaces are literal characters: they must be inside quotes as `" "`, and each join needs its own `+`.

```js
const firstName = "John";
const lastName = "Smith";
console.log("Hello " + firstName + " " + lastName + "."); // Hello John Smith.
```

- Without the `" "` between them you get `Hello JohnSmith`.
- The currency prefix is the same trick applied to a number:

```js
const price = 12.5;
const currencyPrice = "$" + price;   // "$12.5"
console.log("$" + price);            // "$12.5"
```

- This is why the app has no dollar signs at first: the number is pushed into `.textContent` alone. Concatenation prefixes it.
- No template literals and no backticks anywhere — plain `+` and quoted strings only.

## Formatting with `.toFixed(2)`

- Purpose: decide **how many decimal places** to show after the whole number. Argument is the decimal count.

```js
const formattedPrice = price.toFixed(2); // "12.50" from 12.5
```

- `12.5` → `12.50`. `12.567` → `12.57` — it **rounds**, and he traces why: the third digit 6 rounds the second digit up from 6 to 7.
- **Return type is a string**, not a number — the console prints it black instead of blue. He says this explicitly and calls it harmless: the arithmetic was already done in numeric form before `.toFixed` ran.
- Hence ordering matters: calculate with numbers, convert to a display string last.
- In the app, concatenation and `.toFixed` are combined on the same assignment — `"$"` prefix plus the fixed-decimal value:

```js
tipAmountElement.textContent = "$" + tipAmount.toFixed(2);
totalBillElement.textContent = "$" + totalBill.toFixed(2);
```

- Result: `$14.00`, `$84.00`, `$10.75`, `$53.75` instead of bare `14`, `84`, `10.75`.

## Booleans & comparison operators

- Booleans: `true` / `false`, declared directly when needed.

```js
const isValid = true;
const hasError = false;
```

- Premise he builds on: every check a browser runs is a yes/no question answered true or false.
- Comparison operators **always produce a boolean**:

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `>` | greater than | `10 > 5` | `true` |
| `<` | less than | `10 < 5` | `false` |
| `>=` | greater than or equal to | `10 >= 10` | `true` |
| `<=` | less than or equal to | `8 <= 20` | `true` |
| `===` | strict equal — "exactly the same value" | `10 === 10` | `true` |

- `>=` / `<=` are two conditions in one: either side of the pair being satisfied is enough. `10 >= 20` is false; `9 >= 9` is true on the equality branch.
- He teaches **`===` only**, calls it "strict equal", and explicitly defers what *strict* means ("don't worry about what strict means yet"). `==` vs `===` is not explained.
- `!` means **not**: `!==` is "not equal to". Used in the later password-match check (`confirmPassword.value !== password.value`), not in the tip calculator.
- Operator checks against variables, not just literals:

```js
console.log(billAmount > 0);          // true
console.log(tipPercentage < 0);       // false
console.log(tipPercentage <= 20);     // true
```

## Conditionals: `if / else if / else`

- Shape: `if` + parentheses holding a comparison, + curly braces holding the code to run when it is true. `else if` repeats it. `else` takes no parentheses.

```js
if (billAmount > 0) {
  console.log("bill amount is good to go");
} else if (billAmount <= 0) {
  console.log("bill amount can't be negative or zero");
} else {
  console.log("no bill amount has been defined");
}
```

- **First-true-wins**: conditions are tested top to bottom, the first one that evaluates true runs, and every remaining branch is skipped — `else if` and `else` never run after a hit.
- Chain length is unbounded; he says plainly you can have "20 million else ifs".
- `else` is the catch-all that runs only when nothing above matched.
- These are also called conditionals, and validating = checking values are correct, then deciding what to do — comparison operators nested inside `if / else`.

## Validation & error handling

- No `alert`, no `isNaN`, no `return` statements in the tip calculator. The guard is an `if / else if / else` chain that wraps the calculation, with the error text written into the DOM.
- Setup before the chain — **reset the output every run** so stale results and stale errors cannot survive a bad second click:

```js
errorMessageElement.textContent = "";
tipAmountElement.textContent = "0.00";
totalBillElement.textContent = "0.00";
```

- The chain, in his order. Empty checks first, then range checks, calculation last:

```js
if (billInput.value === "") {
  errorMessageElement.textContent = "please enter a bill amount";
} else if (tipPercentageInput.value === "") {
  errorMessageElement.textContent = "please enter a tip percentage";
} else if (billAmount <= 0) {
  errorMessageElement.textContent = "bill amount must be greater than zero";
} else if (tipPercentage < 0) {
  errorMessageElement.textContent = "tip percentage cannot be negative";
} else if (tipPercentage > 100) {
  errorMessageElement.textContent = "tip percentage cannot be greater than 100";
} else {
  // the whole calculation + textContent assignments live here
}
```

- Empty means `""` — "just quotes" — and he suggests prefixing each message with an asterisk to make it stand out.
- The `<= 0` check has to sit **after** the empty check, because `Number("")` is `0` and would otherwise be reported as "must be greater than zero" instead of "please enter a bill amount".
- The happy path is literally the `else`: the calculation block is copy-pasted into it, so it only runs when every prior test failed to trigger.
- The error paragraph already exists in the HTML (`id="error-message"`, styled red); JavaScript only fills its `.textContent`. It is never created or removed — it is emptied and re-filled.
- Verified cases: empty bill → "please enter a bill amount"; bill only → "please enter a tip percentage"; bill 0 → "bill amount must be greater than zero"; tip -1 → "tip percentage cannot be negative"; tip 101 → "tip percentage cannot be greater than 100"; bill 67.98 at 15% → normal result.

## Assembled `calculateTip` (reconstruction of dictated lines)

```js
function calculateTip() {
  const billAmount = Number(billInput.value);
  const tipPercentage = Number(tipPercentageInput.value);

  errorMessageElement.textContent = "";
  tipAmountElement.textContent = "0.00";
  totalBillElement.textContent = "0.00";

  if (billInput.value === "") {
    errorMessageElement.textContent = "please enter a bill amount";
  } else if (tipPercentageInput.value === "") {
    errorMessageElement.textContent = "please enter a tip percentage";
  } else if (billAmount <= 0) {
    errorMessageElement.textContent = "bill amount must be greater than zero";
  } else if (tipPercentage < 0) {
    errorMessageElement.textContent = "tip percentage cannot be negative";
  } else if (tipPercentage > 100) {
    errorMessageElement.textContent = "tip percentage cannot be greater than 100";
  } else {
    const tipAmount = billAmount * tipPercentage / 100;
    const totalBill = billAmount + tipAmount;
    tipAmountElement.textContent = "$" + tipAmount.toFixed(2);
    totalBillElement.textContent = "$" + totalBill.toFixed(2);
  }
}
```

- Prerequisites from the same file: `const billInput = document.getElementById("bill-amount");` and siblings for `tip-percentage`, `calculate-btn`, `error-message`, `tip-amount`, `total-bill`; then `calculateBtn.addEventListener("click", calculateTip);`.

**Custom form validation.** The bonus project: red borders, generated error messages, regex email and password checks.

## The form being validated

Four inputs plus a submit button; every error is created at runtime.

| Piece | Selector used | Notes |
|---|---|---|
| `<form>` | `document.querySelector('form')` | selected by tag, no id/class needed |
| Name | `getElementById('name')` | `nameInput` |
| Email | `getElementById('email')` | `emailInput` |
| Password | `getElementById('password')` | `passwordInput` |
| Confirm password | `getElementById('confirm-password')` | `confirmPasswordInput` |
| Submit | button labelled "Create account" | submits the form |

Reconstructed markup implied by the ids he reads out (not dictated as HTML):

```html
<form>
  <input type="text" id="name" placeholder="Name">
  <input type="text" id="email" placeholder="Email">   <!-- type="email" changed to "text" -->
  <input type="password" id="password" placeholder="Password">
  <input type="password" id="confirm-password" placeholder="Confirm password">
  <button type="submit">Create account</button>
</form>
```

- Error message class used everywhere: `error-message` (class does **not** exist in the CSS — it is created by JS too).
- `script.js` linked with a `<script src="script.js">` at the bottom of `<body>`; sanity check `alert('JS connected')`.
- Start-of-file comment convention: `// DOM elements`, `// event listeners`, then functions.

## Selecting the form's DOM elements

```js
// DOM elements
const form = document.querySelector('form'); // select by tag itself
const nameInput = document.getElementById('name');
const emailInput = document.getElementById('email');
const passwordInput = document.getElementById('password');
const confirmPasswordInput = document.getElementById('confirm-password');
```

- `querySelector` "works very similarly, pretty much almost the same" as `getElementById`, but takes any CSS-style selector:
  - `.form` → by class name
  - `#form` → by id
  - `form` → by tag
- Using `querySelector` is what "a lot of modern JavaScript" looks like; `getElementById` still used for the four inputs.

## Submit handling — `submit` event + `e.preventDefault()`

```js
// event listeners
form.addEventListener('submit', validateForm);

function validateForm(e) {
  e.preventDefault();
}
```

- Listen for `'submit'` on the **form**, not `'click'` on the button: "for forms you're not going to listen for them to click the button — you're listening for the user to submit the form, which is what forms do by default." A click handler on the submit button "is not going to work."
- What the default submit does (demonstrated with `console.log('Form submitted')`): the log appears, then the page **reloads** and the console is wiped. `e.preventDefault()` is a built-in method that "stops the form from just submitting right away and reloading the page" — putting "the brakes on basic form behavior" so the validation code can run first.
- Gotcha stated live: the editor struck through the word `event`, so he switched to `event.preventDefault()` → `e.preventDefault()`. If you rename it to `e`, you **must** also declare `e` as the function parameter or `preventDefault` does not run (he broke it this way on camera). `e` is the common convention.

## Field check logic — first pass

- One flag tracks the whole form; every failing branch flips it:

```js
let formIsValid = true; // "track whether form is valid"
```

- Each input gets an `if` testing for emptiness; `.value` is the same property used on the tip calculator:

```js
if (nameInput.value === '') {
  alert('Please enter your name');
  formIsValid = false;
}
```

- Same pattern for `emailInput` ("Please enter your email"), `passwordInput` ("Please enter your password"), `confirmPasswordInput` ("Please confirm your password").
- Final check of the aggregate flag:

```js
if (formIsValid) {
  alert('The form is valid');
}
```

- At this stage the form still submits after the alerts — that is fine, the checks are only proving the logic.
- **`.trim()` gotcha**: without trim, a name of nothing but spaces is accepted. Add `.trim()` to every `.value` you read:

```js
if (nameInput.value.trim() === '') { ... }
```

- `trim()` "removes any white space" from the input before it is read/submitted; applied to all four inputs ("best practice"), not needed on the `formIsValid` check itself.
- Alerts are called out as "really old, early-'90s JavaScript" visuals — they exist only to prove the logic, then get replaced.

## Creating error messages dynamically — `showError(input, message)`

Function lives **below** `validateForm`, deliberately reusable via parameters:

```js
function showError(input, message) {
  // red border on the offending input
  input.style.borderColor = 'red';

  // create the error paragraph
  const errorMessage = document.createElement('p');
  errorMessage.textContent = message;          // text is the second argument
  errorMessage.classList.add('error-message'); // class created here, not in CSS

  // inline styling of the new class
  errorMessage.style.color = 'red';
  errorMessage.style.fontSize = '14px';
  errorMessage.style.marginTop = '5px';

  // insert below the input
  input.parentElement.appendChild(errorMessage);
}
```

- `input` inside the function is **not** one of the DOM constants — it is the parameter, "acting as a variable right now", so the same function serves every field; the argument decides which field gets the red border and where the message lands.
- Message placement: `input.parentElement.appendChild(errorMessage)` — appended to the input's parent, which he describes as putting the message "underneath the inputs"; note the message only lands directly under its field if each input has its own wrapper element (inference, not stated).
- Calls replace the alerts one by one inside `validateForm`:

```js
if (nameInput.value.trim() === '') {
  showError(nameInput, 'Please enter your name');
  formIsValid = false;
}
// email    → showError(emailInput, 'Please enter your email');
// password → showError(passwordInput, 'Enter a password');
// confirm  → showError(confirmPasswordInput, 'Please confirm your password');
```

- Result on empty submit: red border + one `<p class="error-message">` per bad field. Messages stacking repeatedly is observed here and fixed later.

## Email validation with a regular expression

- Definition given: "a bunch of symbols in between two forward slashes" — the slashes start and end the pattern. Regexes check that the characters entered are legitimate before the form is submitted; heavily used for email, also usable for password rules.
- Stated goal of this particular pattern: confirm an **@ symbol** is present, no "weird" characters (asterisks, ampersands, percent signs); letters plus underscores, dashes and dots are what an email allows; then a real `@` and domain.
- Pattern source: copied from ChatGPT — **he does not read it out**, and the caption never contains it, so the literal pattern cannot be reconstructed. Reconstructed shape only:

```js
// check if the email is legit
const emailPattern = /.../;   // literal not spoken in the transcript — do not trust a guess
```

- Match test via `.test()`, negated with `!` ("exclamation point … stands for not equal to"), added as `else if` so email gets two questions: empty? then matches pattern?

```js
if (emailInput.value.trim() === '') {
  showError(emailInput, 'Please enter your email');
  formIsValid = false;
} else if (!emailPattern.test(emailInput.value)) {
  showError(emailInput, 'Please enter a valid email address');
  formIsValid = false;
}
```

- `.test()` returns a boolean; `!emailPattern.test(...)` = "if the pattern does not match the value".
- **Native-validation collision**: with `type="email"`, the browser's own validation blocked the submit before the JS ran ("we're getting the HTML form validation"). Fix: change the input to `type="text"` to turn HTML validation off so validation is fully custom.

## Password length & confirmation match

Both are `else if` branches chained after the empty checks, each calling `showError` **and** setting `formIsValid = false`:

```js
if (passwordInput.value.trim() === '') {
  showError(passwordInput, 'Enter a password');
  formIsValid = false;
} else if (passwordInput.value.length < 8) {
  showError(passwordInput, 'Password must be at least 8 characters long');
  formIsValid = false;
}

if (confirmPasswordInput.value.trim() === '') {
  showError(confirmPasswordInput, 'Please confirm your password');
  formIsValid = false;
} else if (confirmPasswordInput.value !== passwordInput.value) {
  showError(confirmPasswordInput, 'Passwords do not match');
  formIsValid = false;
}
```

- Minimum length: **8** characters ("at least eight characters"), tested on `.value.length`.
- Equality: `!==` between the confirm field and the password field — "if they don't match".
- Live bug he hit and fixed: a misspelled `.value` produced a line-52 error — reminder that `.value` must be spelled exactly.
- At this point all four checks work, but errors accumulate on every click because nothing removes them.

## Clearing old errors & resetting borders

Runs at the **top of `validateForm`**, right after `preventDefault()`, on every submit:

```js
// find old errors
const oldErrors = document.querySelectorAll('.error-message');

// loop through and remove old error messages
for (let i = 0; i < oldErrors.length; i++) {
  oldErrors[i].remove();
}
```

- `querySelectorAll` is introduced here: same selector logic as `querySelector`, but grabs **all** matches — "grab all of the inputs with an error message currently on it."
- `.remove()` deletes each node; a plain `for` loop (`let i = 0; i < oldErrors.length; i++`) is used, consistent with the rest of the course.
- Because the checks run again in the same submit, old messages disappear and only current failures are re-created — no stacking.
- Borders are reset directly in JS since the red was set inline; below the loop, each input goes back to the original gray:

```js
// reset input borders
nameInput.style.borderColor = '#______'; // caption "d 0 d 5d" — exact gray hex not recoverable
emailInput.style.borderColor = '#______';
passwordInput.style.borderColor = '#______';
confirmPasswordInput.style.borderColor = '#______';
```

- (Hex digits are garbled by the auto-caption; what matters is restoring a neutral gray, not the literal value.)

## Success path

```js
if (formIsValid) {
  alert('Account successfully created');
  form.reset();
}
```

- `form.reset()` is a **built-in browser method**, not written by him — resets every input in the form after the account is created.
- Success is still only an `alert` (no custom success element); everything else is custom.
- `console.log('Form submitted')` is removed once `preventDefault` is proven.

## Gotchas — form validation

- Use the `submit` event on the `<form>`; a `click` handler on the button "is not going to work."
- Without `e.preventDefault()` the page reloads and wipes the console / any feedback — it must be the first thing in the handler.
- `event` was flagged by the editor as deprecated; the convention is `e`, and the parameter must be declared (`function validateForm(e)`), otherwise `preventDefault` references nothing.
- Always `.trim()` input values or whitespace-only entries count as filled in.
- Errors must be deleted at the start of every submit or they stack; borders must be reset or red sticks to fields that are now valid.
- `type="email"` triggers native validation that pre-empts the JS — switch to `type="text"` for a custom flow.
- Email regex here is deliberately "very basic" — at/domain sanity only; real validation belongs on a server too.
- Closing technical advice (from the wrap-up): rebuild this from scratch without AI occasionally to keep the skill sharp; reuse this example later rather than memorizing it.
