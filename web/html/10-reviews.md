# Review Sheets

[Back to index](../../README.md)

## Contents

- [Basic HTML Review](#basic-html-review)
- [Semantic HTML Review](#semantic-html-review)
- [HTML Tables and Forms Review](#html-tables-and-forms-review)

## Basic HTML Review

### HTML Basics

#### What is HTML
- Represents the **content and structure** of a web page

#### Elements
- Building blocks of an HTML document — headings, paragraphs, links, images, etc.
- Most elements have an **opening** and **closing** tag

```html
<elementName>Content goes here</elementName>
```

#### Void elements
- No closing tag, no content — start tag only
- Both forms are acceptable:

```html
<img>
<img />
```

#### Attributes
- Values placed inside the opening tag to provide extra information or behaviour

```html
<element attribute="value"></element>
```

- **Boolean attributes** — presence = true, absence = false (e.g. `disabled`, `readonly`, `required`)

#### Comments

```html
<!-- This is an HTML comment -->
```

---

### Common HTML Elements

| Element | Purpose |
|---|---|
| `<h1>`–`<h6>` | Headings — `h1` is most important, `h6` least |
| `<p>` | Paragraph |
| `<img src="" alt="">` | Image — `src` required, `alt` recommended |
| `<body>` | Represents the visible content of the page |
| `<section>` | Divides content into thematic sections (semantic) |
| `<div>` | Generic container — no semantic meaning |
| `<a href="">` | Anchor/link — `href` sets the destination |
| `<ul>` / `<ol>` | Unordered / ordered list |
| `<li>` | List item (used inside `ul` or `ol`) |
| `<em>` | Emphasis |
| `<strong>` | Strong importance / urgency |
| `<figure>` | Groups images or diagrams |
| `<figcaption>` | Caption for content inside `<figure>` |
| `<main>` | Main content of the page |
| `<footer>` | Bottom of the page — copyright, links |

```html
<!-- lists -->
<ul><li>Item</li></ul>
<ol><li>Item</li></ol>

<!-- figure -->
<figure>
  <img src="cats.jpg" alt="Two cats sleeping." />
  <figcaption>Cats hate other cats.</figcaption>
</figure>

<!-- footer -->
<footer>
  <p>No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a></p>
</footer>
```

---

### IDs and Classes

| | `id` | `class` |
|---|---|---|
| Unique per page | Yes | No |
| Spaces allowed | No (use `-` or `_`) | Yes (each word = separate class) |
| CSS selector | `#id-name` | `.class-name` |
| Best for | Targeting one specific element | Styling groups of elements |

```html
<h1 id="title">Movie Review Page</h1>
<div id="red-box"></div>
<div class="box red-box"></div>
<div class="box blue-box"></div>
```

---

### HTML Entities

Used to display reserved or special characters as plain text:

| Symbol | Named | Decimal | Hex |
|---|---|---|---|
| `<` | `&lt;` | `&#60;` | `&#x3C;` |
| `>` | `&gt;` | `&#62;` | `&#x3E;` |
| `&` | `&amp;` | `&#38;` | `&#x26;` |
| `©` | `&copy;` | `&#169;` | `&#xA9;` |
| `€` | `&euro;` | `&#8364;` | `&#x20AC;` |

```html
<p>This is an &lt;img /&gt; element</p>
```

---

### Linking Resources

#### `<link>` — external stylesheets, fonts, icons

```html
<link rel="stylesheet" href="./styles.css" />
<link rel="icon" href="favicon.ico" />
```

#### `<script>` — external JavaScript (best practice)

```html
<!-- inline (avoid in real projects) -->
<script>alert("Hello");</script>

<!-- external file (recommended) -->
<script src="./script.js"></script>
```

> Place `<script>` at the **end of `<body>`** so HTML loads before JavaScript runs.

---

### HTML Boilerplate

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Page Title</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <!-- content goes here -->
    <script src="./script.js"></script>
  </body>
</html>
```

| Part | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares HTML5 |
| `<html lang="en">` | Root element — sets page language |
| `<head>` | Behind-the-scenes metadata |
| `<meta charset="UTF-8">` | Character encoding — supports all languages and symbols |
| `<meta name="viewport">` | Responsive layout on mobile |
| `<title>` | Text shown in the browser tab |
| `<body>` | All visible page content |

---

### SEO and Social Sharing

#### Meta description
```html
<meta name="description" content="Short description of the page." />
```

#### Open Graph tags

```html
<meta property="og:title" content="freeCodeCamp.org" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://www.freecodecamp.org" />
<meta property="og:image" content="https://example.com/image.png" />
```

| Property | Purpose |
|---|---|
| `og:title` | Title shown in social media previews |
| `og:type` | Content type (`website`, `article`, `video`) |
| `og:url` | Canonical URL for the post |
| `og:image` | Preview image (recommended: 1200×630px min) |

---

### Media

#### `<audio>`

```html
<audio src="audio.mp3" controls loop muted></audio>

<!-- multiple formats for browser compatibility -->
<audio controls>
  <source src="audio.ogg" type="audio/ogg" />
  <source src="audio.wav" type="audio/wav" />
  <source src="audio.mp3" type="audio/mpeg" />
</audio>
```

#### `<video>`

```html
<video src="video.mp4" controls loop muted poster="thumbnail.jpg" width="400"></video>
```

#### Audio/Video attributes

| Attribute | Type | Purpose |
|---|---|---|
| `controls` | boolean | Shows playback controls |
| `loop` | boolean | Replays continuously |
| `muted` | boolean | Starts muted |
| `autoplay` | boolean | Plays automatically |
| `poster` | — | Image shown while video loads (video only) |

#### `<iframe>` — embed external content

```html
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  width="560"
  height="315"
  title="Video title"
  allowfullscreen
></iframe>
```

#### Media optimisation

| Factor | Recommendation |
|---|---|
| Size | Match image dimensions to display size |
| Format | Prefer `WEBP` or `AVIF` over `PNG`/`JPG` |
| Compression | Lossless (PNG) = no quality loss / Lossy (JPG) = permanent data loss |

#### SVGs

- **Scalable Vector Graphic** — paths and equations, not pixels
- Scales to any size without quality loss
- Stored in XML — editable directly in HTML

```html
<svg width="100" height="100" viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="45" fill="yellow" />
</svg>
```

---

### Paths

| Syntax | Meaning |
|---|---|
| `/` | Path separator |
| `./` | Current directory |
| `../` | Parent directory (one level up) |

| Type | Includes protocol/domain | Use when |
|---|---|---|
| Absolute path | No | Referencing from root on local machine |
| Absolute URL | Yes | Linking to external websites |
| Relative path | No | Linking within the same site |

```html
<img src="./photo.jpg" />           <!-- same folder -->
<link href="../src/styles.css" />   <!-- one level up -->
<a href="https://example.com">      <!-- external site -->
```

---

### `target` Attribute

| Value | Opens in |
|---|---|
| `_self` | Same tab (default) |
| `_blank` | New tab |
| `_parent` | Parent browsing context |
| `_top` | Top-most browsing context (escapes all frames) |

```html
<a href="https://freecodecamp.org" target="_blank">Open in new tab</a>
```

---

### Link States

Must be written in this order in CSS:

```css
a:link    { color: blue; }     /* not yet visited */
a:visited { color: purple; }   /* already visited */
a:hover   { color: red; }      /* cursor over link */
a:focus   { color: green; }    /* focused via Tab key */
a:active  { color: black; }    /* being clicked */
```

> Mnemonic: **L**o**V**e **H**ates **F**ear and **A**nger

## Semantic HTML Review

### Why semantic HTML matters

- **Accessibility** — screen readers use semantic meaning to describe content
- **SEO** — search engines better understand and rank your content
- **Maintainability** — code is easier to read and navigate
- Use **CSS** for visual styling — not presentational HTML elements

---

### Structural hierarchy

- `<h1>` is the highest level, `<h6>` the lowest
- Never skip heading levels (e.g. `h1` → `h3`)
- Only one `<h1>` per page

---

### Semantic vs presentational

| Type | Examples | Status |
|---|---|---|
| Presentational | `<center>`, `<big>`, `<font>` | Deprecated — avoid |
| Semantic | `<header>`, `<nav>`, `<figure>` | Recommended |

---

### Semantic layout elements

#### `<header>` — document or section header
```html
<header>
  <h1>CatPhotoApp</h1>
  <p>Welcome to our cat gallery.</p>
</header>
```

#### `<main>` — main page content
```html
<main>
  <section>
    <h2>Cat Photos</h2>
  </section>
</main>
```

#### `<section>` — thematic content group
```html
<section>
  <h2>About Me</h2>
  <p>Hi, I am Jane Doe.</p>
</section>
```

#### `<nav>` — navigation links
```html
<nav>
  <ul>
    <li><a href="#photos">Photos</a></li>
    <li><a href="#videos">Videos</a></li>
  </ul>
</nav>
```

#### `<figure>` + `<figcaption>` — image with caption
```html
<figure>
  <img src="cats.jpg" alt="Two tabby kittens sleeping." />
  <figcaption>Cats <strong>hate</strong> other cats.</figcaption>
</figure>
```

---

### Text-level semantic elements

#### Emphasis and importance

| Element | Name | Purpose | Default style |
|---|---|---|---|
| `<em>` | Emphasis | Stress emphasis that changes meaning | Italic |
| `<i>` | Idiomatic text | Foreign terms, technical terms, alternative voice | Italic |
| `<strong>` | Strong importance | Urgent or critical information | Bold |
| `<b>` | Bring attention to | Keywords, product names — no added importance | Bold |

```html
<p>Never give up on <em>your</em> dreams.</p>
<p>There is a certain <i lang="fr">je ne sais quoi</i> in the air.</p>
<p><strong>Warning:</strong> This product may cause allergic reactions.</p>
<p>We tested the <b>SuperSound 3000</b> and the <b>QuickCharge Pro</b>.</p>
```

---

#### Lists

##### Description list — key-value pairs
```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
</dl>
```

---

#### Quotations

| Element | Use for |
|---|---|
| `<blockquote cite="">` | Extended quotes from another source |
| `<q cite="">` | Short inline quotes |
| `<cite>` | Title of a referenced work — visible to user |

```html
<!-- block quote with visible attribution -->
<blockquote cite="https://www.example.com">
  "Can you imagine what it would be like to be a successful developer?"
</blockquote>
<p>—Quincy Larson, <cite>How to Learn to Code and Get a Developer Job.</cite></p>

<!-- inline quote -->
<p>As Quincy Larson said, <q cite="https://www.example.com">Momentum is everything.</q></p>
```

---

#### Abbreviations
```html
<p><abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.</p>
```

---

#### Contact address
```html
<address>
  <p>1234 Elm Street<br />Springfield, IL</p>
  <p><a href="mailto:contact@company.com">contact@company.com</a></p>
</address>
```

---

#### Date and time
```html
<p>The reservations are for <time datetime="20:00">20:00</time>.</p>
<p>The event is on <time datetime="2024-06-15T15:00">June 15 at 3 PM</time>.</p>
```

> ISO 8601 format: `YYYY-MM-DDThh:mm:ss` — `T` separates date from time.

---

#### Superscript and subscript

```html
<p>2<sup>2</sup> is 4.</p>          <!-- exponent -->
<p>She came 1<sup>st</sup>.</p>     <!-- ordinal -->
<p>CO<sub>2</sub></p>               <!-- chemical formula -->
```

---

#### Code

```html
<!-- inline -->
<p>Use <code>color: blue;</code> to set the text colour.</p>

<!-- multi-line block -->
<pre>
  <code>
    body {
      color: red;
    }
  </code>
</pre>
```

---

#### Annotation elements

| Element | Purpose | Default style |
|---|---|---|
| `<u>` | Non-textual annotation (e.g. spelling errors) | Underline |
| `<s>` | No longer accurate or relevant | Strikethrough |
| `<ruby>` | Pronunciation/meaning for East Asian text | Annotation above |

```html
<p>Fix the <u>spling</u> errors.</p>
<p><s>The hike is at noon.</s> The hike has been canceled.</p>
<ruby>明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp></ruby>
```

---

#### Internal links

Link to another section on the same page using `href="#id"`:

```html
<a href="#about-section">Go to About Section</a>

<section id="about-section">
  <h2>About</h2>
  <p>This is the about section.</p>
</section>
```

> Common uses: skip links, table of contents, long pages with multiple sections.

## HTML Tables and Forms Review

### Form elements and attributes

#### `<form>`
```html
<form method="POST" action="url-goes-here">
  <!-- inputs go here -->
</form>
```

| Attribute | Purpose |
|---|---|
| `action` | URL where form data is sent on submission |
| `method` | HTTP method — `GET` or `POST` |

---

#### `<input>` — input field

| Attribute | Purpose |
|---|---|
| `type` | Type of input — `text`, `email`, `number`, `radio`, `checkbox`, etc. |
| `placeholder` | Hint text shown before the user types |
| `value` | Pre-set value — also sets button text for `type="button"` |
| `name` | Key used when form data is submitted — groups radio buttons |
| `size` | Number of visible characters in the field |
| `min` / `max` | Minimum/maximum value for number inputs |
| `minlength` / `maxlength` | Minimum/maximum character count |
| `required` | Field must be filled before submission |
| `disabled` | Field cannot be interacted with |
| `readonly` | Field is visible and focusable but not editable |

```html
<!-- text input -->
<input type="text" id="name" name="name" placeholder="e.g. Quincy Larson"
  size="20" minlength="5" maxlength="30" required />

<!-- number input -->
<input type="number" id="quantity" name="quantity" min="2" max="10" disabled />

<!-- button via input -->
<input type="button" value="Show Alert" />
```

---

#### `<label>` — input label

| Association | How |
|---|---|
| Implicit | Nest `<input>` inside `<label>` |
| Explicit | Match `for` on `<label>` with `id` on `<input>` |

```html
<!-- implicit -->
<label>
  Full Name:
  <input type="text" />
</label>

<!-- explicit -->
<label for="email">Email Address:</label>
<input type="email" id="email" />
```

---

#### `<button>` — clickable button

```html
<button type="button">Show Form</button>   <!-- no default action -->
<button type="submit">Submit Form</button> <!-- submits the form -->
<button type="reset">Reset Form</button>   <!-- clears all inputs -->
```

---

#### `<fieldset>` and `<legend>` — grouping inputs

```html
<!-- radio group -->
<fieldset>
  <legend>Was this your first time at our hotel?</legend>
  <label for="yes-option">Yes</label>
  <input id="yes-option" type="radio" name="hotel-stay" value="yes" />
  <label for="no-option">No</label>
  <input id="no-option" type="radio" name="hotel-stay" value="no" />
</fieldset>

<!-- checkbox group -->
<fieldset>
  <legend>Why did you choose to stay at our hotel?</legend>
  <label for="location">Location</label>
  <input type="checkbox" id="location" name="location" value="location" />
  <label for="price">Price</label>
  <input type="checkbox" id="price" name="price" value="price" />
</fieldset>
```

| Element | Purpose |
|---|---|
| `<fieldset>` | Groups related inputs together |
| `<legend>` | Caption describing the group |

---

### Form states

| State | Triggered by | Can focus | Can edit |
|---|---|---|---|
| Default | Page load | Yes | Yes |
| Focused | Click or `Tab` key | Yes | Yes |
| Disabled | `disabled` attribute | No | No |
| Readonly | `readonly` attribute | Yes | No |

---

### Table elements and attributes

#### Element reference

| Element | Purpose |
|---|---|
| `<table>` | Container for the entire table |
| `<caption>` | Title shown above the table |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups body/data rows |
| `<tfoot>` | Groups footer rows |
| `<tr>` | A single table row |
| `<th>` | Header cell — labels a row or column |
| `<td>` | Data cell — contains the actual data |

#### `colspan` attribute
Spans a cell across multiple columns:

```html
<td colspan="2">Average Grade</td>
```

#### Full table example

```html
<table>
  <caption>Exam Grades</caption>
  <thead>
    <tr>
      <th>Last Name</th>
      <th>First Name</th>
      <th>Grade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Davis</td>
      <td>Alex</td>
      <td>54</td>
    </tr>
    <tr>
      <td>Doe</td>
      <td>Samantha</td>
      <td>92</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">Average Grade</td>
      <td>78</td>
    </tr>
  </tfoot>
</table>
```

---

### HTML tools

| Tool | Purpose |
|---|---|
| **HTML validator** | Checks HTML syntax against official standards — catches errors and warnings |
| **DOM inspector** | Inspect and explore the HTML structure of a live page |
| **DevTools** | Full browser toolkit — debug HTML, CSS, JavaScript, network requests, and more |

#### Opening DevTools

| Method | Shortcut |
|---|---|
| Right-click page | Select **Inspect** |
| PC | `Ctrl` + `Shift` + `I` |
| Mac | `Cmd` + `Option` + `I` |

#### Key DevTools tabs

| Tab | Purpose |
|---|---|
| **Elements** | View and edit the HTML/CSS of the page |
| **Console** | See errors, warnings, and logs |
