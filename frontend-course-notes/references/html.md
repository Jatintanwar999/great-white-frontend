# HTML — reference

Part 1 of the [Frontend Web Development Full Course](../SKILL.md). Covers what HTML is, tags vs elements, attributes, comments, tooling, boilerplate, semantic landmarks, images, headings, figures, iframes, forms, and the complete Great White Sharks HQ multi-page site build.

**Video:** 00:00 – 1:47:04

## What HTML is

- HTML = **H**ypertext **M**arkup **L**anguage.
- *Hypertext*: documents connected to each other through hyperlinks — every website is a document that links to other documents.
- *Markup*: marking up content to tell the browser what the content means / represents.
- *Language*: the standardized syntax and rules for the web — what browsers understand. A page must be HTML or it will not render.
- Markup describes meaning, not appearance: `<h1>Rise and Shine Coffee</h1>` makes that text the page's top-level heading because the tag says so.
- HTML is the structure under every web page, including React and other framework pages; right-click → **View page source** shows head, body, nav and tags.

## Tags vs elements

- A **tag** is whatever sits between `<` and `>`, e.g. `p`, `h1`, `div`.
- An **opening tag** is `<p>`. A **closing tag** is identical but with a forward slash: `</p>`.
- An **element** is opening tag + content + closing tag:

```html
<p>Hello World</p>
```

- Tags are the pieces; the element is the complete structure.
- Some elements have only an opening tag and no closing tag: `meta`, `img`, `br`, `input`.

## Attributes

- Attribute syntax is **name = value in quotes**: attribute name, equal sign, quoted value.
- Attributes add extra information and behavior to an element.
- Anchor: `<a>` — "a" stands for anchor. Links to another website or another file on the same site.
- `href` holds the destination; its value is a URL or a relative file path.

```html
<a href="about.html">About Us</a>
```

- In that element: `href` is the attribute, `about.html` is the value (another file on the same site), "About Us" is the link text that displays.
- Image source and alt:

```html
<img src="coffee.jpeg" alt="A cup of coffee">
```

- `src` = source. Accepts an external URL or a local file in a folder.
- `alt` does two jobs: shows description text if the image fails to load, and is read by screen readers for blind users. Best practice on every image.
- Other attributes he names as commonly seen: `class`, `id`, `title`, `target`, `width`, `height`, `placeholder`.
- Attributes are not memorized; two or three get used constantly and the rest are looked up.

## HTML comments

```html
<!-- Navigation Start -->
<!-- Navigation End -->
```

- Structure: `<!--` … `-->`.
- Can be a single line or span multiple lines (press enter inside the comment).
- Common use: marking section boundaries ("navigation start", "navigation ends") so other developers — or you months later — can orient in the file.
- Comments are invisible on the rendered page; they exist only in the source file.

## Tooling, files, and preview workflow

- Editor: **Visual Studio Code** (code.visualstudio.com). Gives autocomplete, file/folder management, code search, AI integration.
- Project folder: create on disk (e.g. `html-website`), open in VS Code by dragging the folder into the editor or **File → Open Folder**.
- File naming rule: **lowercase, words separated by dashes** (`html-website`, `welcome-area`, `main-homepage-shark.jpeg`).
- Create files with the new-file icon in the Explorer.
- **`index.html` is the default homepage.** A browser opening the folder looks for `index.html` first and shows it as the site's first page. Every website has one.
- Preview method 1: double-click `index.html` on disk — opens in the default browser.
- Preview method 2: **Live Server** extension — Extensions panel → search "live" → install Live Server → VS Code restarts → a **Go Live** button appears in the bottom-right status bar. Clicking it opens the page and **auto-refreshes on every save**.
- Saving is required for the change to appear. An unsaved file shows a white dot on its tab. Save with **Cmd/Ctrl + S** or **File → Save**.
- Nesting: child elements are indented inside their parent so the hierarchy is visible. VS Code auto-indents on save.
- Shortcuts used: **Cmd/Ctrl + B** toggles the file Explorer; **Shift+Alt+Down** (Mac: Shift+Option+Down) duplicates the current line down.

## Document structure (boilerplate)

- Shortcut in VS Code: type `!` then **Tab** (Shift+1, then Tab) to emit the full boilerplate. It does not need to be memorized — the shortcut, a website, or AI can supply it.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Great White Sharks HQ</title>
</head>
<body>

</body>
</html>
```

- `<!DOCTYPE html>` — declares the document type as HTML.
- `<html lang="en">` — `lang` is the language attribute. `en` = English; other codes for other languages (`fr` for French, etc.). Setting it is best practice.
- `<head>` — holds information the browser reads to know what the page is about and how to display it. Metadata lives here.
- `<meta charset="UTF-8">` — UTF-8 means anything a keyboard can produce (emoji, punctuation, every letter) is displayable. It is the default; do not change it.
- Viewport meta — he describes it as `name` + `content` with initial-scale 1.0; it is what makes the site behave correctly on mobile, tablet, and desktop. Its real effect is deferred to CSS.
- `<title>` — the text shown in the browser tab / window title. One per page.
- `<body>` — everything between the body tags is what renders on the page. All visible content goes inside it.
- `</html>` — marks the end of the document.
- You do not need to write the boilerplate from memory; you do need to know what each tag does.

## Semantic landmarks: header, nav, main, footer, div

- HTML5 semantic tags each describe what they contain, which is why they are preferable to generic containers.
- `<header>` — top of the document, same idea as a header in Word/Docs.
- `<nav>` — the navigation area; nested inside `<header>`.
- `<main>` — the main content of the page; more specific than `body`. One per page in this build.
- `<footer>` — content at the very bottom of the page.
- `<div>` — short for divider. A generic catch-all tag that puts an "imaginary box" around content. It carries no meaning. Becomes important in CSS for styling, boxing, and positioning.
- `class` attribute — a name for the box so the content can be targeted later. Dashed, lowercase (`welcome-area`, `shark-info`).
- Why semantic over div: the browser knows exactly what each region is; making everything a div "wouldn't be good practice, it wouldn't be semantic."
- Caveat he states: very few real developers write 100% perfect semantic HTML everywhere; use semantic tags where you can and look up the rest.

Build order on `index.html`, top to bottom:

```html
<body>
  <header>
    <nav> … </nav>
  </header>
  <main>
    <div class="welcome-area"> … </div>
    <div class="shark-info"> … </div>
  </main>
  <footer> … </footer>
</body>
```

## Navigation links and lists

- Nav bars are always made of lists; this has been true since early HTML.
- `<ul>` = unordered list (bulleted by default). `<li>` = list item. `<a>` inside each `li`.
- Nesting order: `nav > ul > li > a`.
- `href="#"` is a placeholder — it goes nowhere and by default jumps to the top of the page.
- The four links are Home, About, Blog, Contact.

```html
<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="blog.html">Blog</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

- The nav block is copied identically into every page; that is how site-wide navigation works.

## Images: img, src, alt, width, height

- Source images from a free-license library (he uses Pixabay, ~6.2M free images). Using copyrighted images risks a takedown/cease-and-desist on a live site.
- One shared image folder for the whole site, named `img` (or `image`/`images` — his preference is `img` to match the tag).
- Rename downloaded files descriptively, including which page they belong to (`main-homepage-shark`, `ai-shark-home`, `shark-scuba-diver-home`, `about-shark`, `blog-img1`…).
- `img` takes no closing tag.
- `src` accepts a relative path into the folder (`img/main-homepage-shark.jpeg`) or an external URL.
- `alt` is required practice: fallback text when the image fails, and screen-reader description.
- `height` and `width` attributes use pixel values (`px` = pixels) and stop the image rendering at its natural full size.

```html
<img src="img/main-homepage-shark.jpeg"
     alt="Great white shark breaching water"
     height="300" width="500">
```

- Sizes used on the homepage: hero 300×500, secondary 200×400. On the about page 300×400; on blog posts 300×415 then 250 high. Values are tuned by eye in the browser.

## Headings

- `<h1>` through `<h6>`. `h1` is the largest and boldest by default; the higher the number, the smaller the default text.
- **Rule: one `h1` per page.** More than one will not break the page, but it violates best practice.
- Real-world usage is mostly `h1`, `h2`, `h3`; occasionally `h4`; `h5`/`h6` essentially never.
- Final sizes are controlled by CSS later, not by choosing a heading level for appearance.
- Headings on the site: `h1` per page (`Welcome to Great White Sharks HQ`, `About`, `Blog`, `Contact Us`), `h2` for section and post titles.

## Paragraphs and line breaks

```html
<p>The great white shark is the king of the ocean.</p>
```

- `<p>` = paragraph. Block-level spacing between paragraphs is automatic.
- **Whitespace in the source does not affect output.** Pressing Enter and indenting inside text renders as a single space.
- `<br>` = line break, opening tag only, no closing tag. Forces text onto the next line.
- Multiple `<br>` can create spacing, but that is messy; a new `<p>` is the better practice.
- Used once deliberately on the homepage: two `<br>` before the footer so it is not jammed against the "Read the blog" link.

## figure and figcaption

- `<figcaption>` is the caption element for an image — "like a paragraph just for images" — placed immediately after the `img`.
- Wrapping image + caption in `<figure>` makes the pair semantic. Structure: `figure > img + figcaption`.

```html
<figure>
  <img src="img/ai-shark-home.jpeg"
       alt="Great white swimming through the water"
       height="200" width="400">
  <figcaption>Great white hunting for food.</figcaption>
</figure>
```

- On the about page he wraps the lone image in `figure` with no caption, purely for semantics.
- Reusable pattern: copy a whole `shark-info` div, swap heading, image, alt, caption to get a new section cheaply.

## Lorem ipsum placeholder text

- Placeholder Latin text stands in for real copy on demos and unfinished pages.
- VS Code shortcut: type `lorem` followed by a word count, then Tab — `lorem50` yields 50 words, `lorem100` yields 100.
- Used at 100, 50, 40 words across the site; each blog post gets three `lorem50` paragraphs.

## Embedding video with iframe

- YouTube → Share → **Embed** produces an `<iframe>` snippet; paste it into the page.
- `iframe` shares the same attributes as images: `height`, `width`, and `src`.
- `src` here takes a **URL directly**, not a file path.
- The snippet also carries extra attributes supplied by YouTube (e.g. `title`); they do not need to be memorized.
- Player controls, fullscreen, etc. come built in because the frame is bound to YouTube.

```html
<iframe width="560" height="315"
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="YouTube video player"></iframe>
```

- The embed sits inside a `shark-info` div under an `h2` ("Check out our latest great white video").

## HTML entities

- An entity writes a character that would otherwise be awkward in source: `&` + name + `;`.
- Copyright symbol: `&copy;` → © (ampersand is Shift+7).

```html
<footer>
  &copy; 2026 Great White Sharks HQ
</footer>
```

## Multi-page site: files, linking, page titles

- Pages are separate files at the site root, each with the `.html` extension so the editor and browser know it is an HTML page:

```
html-website/
├── index.html
├── about.html
├── blog.html
├── contact.html
└── img/
    ├── main-homepage-shark.jpeg
    ├── ai-shark-home.jpeg
    ├── shark-scuba-diver-home.jpeg
    ├── about-shark.jpeg
    ├── blog-img1.jpeg
    ├── blog-img2.jpeg
    └── blog-img3.jpeg
```

- Nav `href` values are relative filenames: `index.html`, `about.html`, `blog.html`, `contact.html`. Home links to `index.html`, not `home.html`.
- Build each extra page by copying all of `index.html`, then deleting the contents of `<main>` while keeping `<header>`/`nav` and `<footer>`.
- Page titles use a pipe separator: `Great White Sharks HQ | About` (pipe = Shift+backslash, the key above Enter). Full titles then identify each page in the tab.
- Each page gets its own `h1` naming the page.
- Every page must interlink: navigation everywhere, plus in-page calls to action pointing at other pages.
- The homepage's "Read the blog" anchor is changed from `href="#"` to `href="blog.html"` once that file exists.
- The blog page ends with `<a href="index.html">Go back to homepage</a>`.

## Page builds: about and blog

About (`about.html`, inside `<main>`, below the `h1`):

```html
<h1>About</h1>
<figure>
  <img src="img/about-shark.jpeg"
       alt="Shark swimming in open water"
       height="300" width="400">
</figure>
<h2>All About Great White Sharks HQ</h2>
<p>…lorem50…</p>
<p>…lorem40…</p>
<a href="contact.html">Contact us here to learn more</a>
```

- The trailing anchor is the page's call to action, pushing the visitor to the contact page.

Blog (`blog.html`, inside `<main>`, below the `h1`):

- `<article>` is the semantic element for a self-contained post. Three `article` blocks, one per post.
- Each article: image (optionally in `figure`) → `h2` post title → three `lorem50` paragraphs.
- Post content: "Sharks Swim Together" (`blog-img1`, alt "sharks swimming together"), "Sharks Like to Hunt at Night" (`blog-img2`, alt "shark hunts at night"), "Visit Our New Shark Exhibit" (`blog-img3`, alt "a massive shark aquarium").
- New articles are made by copying an existing `article` and swapping image, alt, and `h2`.

```html
<article>
  <figure>
    <img src="img/blog-img1.jpeg" alt="Sharks swimming together" height="250" width="415">
  </figure>
  <h2>Sharks Swim Together</h2>
  <p>…lorem50…</p>
  <p>…lorem50…</p>
  <p>…lorem50…</p>
</article>
```

## Inline text formatting: strong and em

- `<strong>` renders text bold.
- `<em>` renders text italic.
- Both are **nested tags** — they sit inside a `p` and wrap part of the text.
- Stated rule: on a real site, use CSS for this kind of styling, not HTML tags. The tags are shown for knowledge only.

```html
<p><strong>Entire paragraph text wrapped here.</strong></p>
<p><em>First four words</em> then the rest of the sentence.</p>
```

## Forms: form, input, textarea, label

- Forms are the backbone of the web: strip away images and video and an app is forms sending data to a database.
- `<form>` wraps the fields. It is emitted with an `action` attribute (the submit destination) — delete it for now, since there is no server to receive the data.
- `<label>` = field caption. Its `for` attribute names the field it belongs to (`fname`, `lname`, `email`); the visible text goes between the tags.
- `<input>` takes no closing tag. `type` selects the kind of field.
- `type="text"` is a plain one-line field; `placeholder` supplies greyed-out hint text.
- `type="email"` is used for the email field instead of `text`.
- `<textarea>` is a multi-line box the user can resize. Text placed between its tags acts as placeholder text (`placeholder` also works).
- `type="submit"` with a `value` attribute produces the submit button; `value` is the button label.
- `name` and `id` attributes (supplied by autocomplete) are removed — they matter for sending data to a server, not for barebones HTML.
- `<br>` before a field pushes it onto its own line so the form does not crowd on small screens.

```html
<form>
  <label for="fname">First Name:</label>
  <input type="text" placeholder="First Name">

  <label for="lname">Last Name:</label>
  <input type="text" placeholder="Last Name">
  <br><br>
  <label for="email">Email</label>
  <input type="email" placeholder="email@example.com">
  <br><br>
  <label for="subject">Subject</label>
  <textarea>Write your message here</textarea>
  <br><br>
  <input type="submit" value="Submit">
</form>
```

- The contact page opens with a paragraph of instructions above the form (respond within two business days; check spam).
- Without `action` the form goes nowhere — it is markup practice only at this stage.

## Finished homepage outline

```html
<body>
  <header>
    <nav><ul><li><a href="index.html">Home</a></li> … </ul></nav>
  </header>
  <main>
    <div class="welcome-area">      img + h1 + p
    <div class="shark-info">        h2 + figure(img + figcaption) + p (lorem100)
    <div class="shark-info">        h2 + figure(img + figcaption) + p
    <div class="shark-info">        h2 + iframe
    <div class="shark-info">        h2 + p + a[href="blog.html"]
    <br><br>
  </main>
  <footer>&copy; 2026 Great White Sharks HQ</footer>
</body>
```

- Section headings in order: "What's new in the great white world", "Are You Brave Enough to Swim With a Great White?", "Check out our latest great white video", "Check out our cool great white shark blog for more awesome news".
- Each `shark-info` div is one independent section; copying a whole block and swapping its contents is the standard workflow.

## Anything else worth knowing

- Looking up unknown elements is normal: ask for "how do I add audio in HTML" and you get `<audio>` with a nested `<source src="…">` — the nesting and `src` are already familiar from this material.
- Raw HTML looks plain without CSS; that plainness is the actual structure of every site.
