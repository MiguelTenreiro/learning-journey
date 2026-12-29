# Semantic HTML

[Back to index](../../README.md)

## Contents

- [Why Semantic HTML Matters](#why-semantic-html-matters)
- [Structural Hierarchy in HTML](#structural-hierarchy-in-html)
- [Presentational vs Semantic HTML](#presentational-vs-semantic-html)
- [`<em>` vs `<i>` — Emphasis vs Idiomatic Text](#em-vs-i--emphasis-vs-idiomatic-text)
- [`<strong>` vs `<b>` — Strong Importance vs Bring Attention To](#strong-vs-b--strong-importance-vs-bring-attention-to)
- [Description Lists in HTML](#description-lists-in-html)
- [Block and Inline Quotes in HTML](#block-and-inline-quotes-in-html)
- [Abbreviations in HTML](#abbreviations-in-html)
- [Displaying Addresses in HTML](#displaying-addresses-in-html)
- [Displaying Times and Dates in HTML](#displaying-times-and-dates-in-html)
- [Superscript and Subscript in HTML](#superscript-and-subscript-in-html)
- [Representing Code in HTML](#representing-code-in-html)
- [The `<u>`, `<s>`, and `<ruby>` Elements](#the-u-s-and-ruby-elements)

## Why Semantic HTML Matters

### What is semantics in HTML

- Semantics = the **meaning** of elements in a language
- Each HTML element conveys **special information** about its content
- Think of an HTML document like a text document — headings, paragraphs, bold text all have meaning

```html
<!-- <p> semantically means "a paragraph of text" -->
<p>
  Let me tell you about my fantastic holiday in Paris.
  I saw the impressive Eiffel Tower up close!
</p>
```

> The `<div>` element is one of the very few HTML elements with **no semantic meaning**.

---

### Why semantic HTML matters

#### 1. Accessibility
- Ensures the best experience for users with **assistive technology** like screen readers
- Screen readers rely on semantic meaning to describe content correctly

#### 2. SEO
- Proper semantic elements can **improve search engine rankings**
- Search engines better understand the structure and relevance of your content

#### 3. Developer experience
- Easier to read and navigate your own code
- Instead of sifting through generic `<div>` elements, you can go straight to `<nav>`, `<header>`, `<footer>`, etc.

---

### Semantic vs non-semantic

```html
<!-- ⚠️ avoid — no meaning, hard to read -->
<div>
  <div>My Website</div>
  <div>Welcome to my page</div>
</div>

<!-- ✅ correct — clear meaning at a glance -->
<header>
  <h1>My Website</h1>
  <nav>...</nav>
</header>
<main>
  <p>Welcome to my page</p>
</main>
```

---

### Key takeaway

Using the **right element for the right content** improves:
- Accessibility for all users
- Visibility on search engines
- Readability and maintainability of your code

## Structural Hierarchy in HTML

### What is structural hierarchy

- The correct, logical ordering of **heading elements** in an HTML document
- Think of it like a text document — headings, subheadings, and body text follow a clear order

---

### Heading levels

| Element | Role | Notes |
|---|---|---|
| `<h1>` | Top-level heading | Typically only **one per page** — comes before all content |
| `<h2>` | Subheading | Always after `<h1>` — multiple allowed, used to separate sections |
| `<h3>` | Sub-subheading | Always after `<h2>` — never skip directly from `<h1>` |
| `<h4>`–`<h6>` | Deeper levels | Follow the same rule — never skip levels |

---

### Correct vs incorrect hierarchy

```html
<!-- ✅ correct — logical order, multiple h2s allowed -->
<section>
  <h1>freeCodeCamp</h1>
  <h2>Learn Front-End Development</h2>
  <h2>Learn Back-End Development</h2>
</section>

<!-- ⚠️ incorrect — h3 appears before h2 -->
<section>
  <h1>freeCodeCamp</h1>
  <h3>Introduction to HTML</h3>
  <h2>Learn Front-End Development</h2>
</section>
```

---

### Don't use headings for styling

```html
<!-- ⚠️ avoid — using h1 just to get large text -->
<article>
  <p>Here is some <h1>Large Text</h1></p>
</article>

<!-- ✅ correct — use the right element, style with CSS -->
<article>
  <p class="large-text">Here is some large text</p>
</article>
```

> Choose the heading level that fits the **document structure**, not the visual style you want.

---

### Why hierarchy matters

#### Accessibility
- Screen readers rely on heading structure to **navigate and announce content**
- An `<h3>` after an `<h1>` (skipping `<h2>`) may make users think they missed content

#### SEO
- Search engines parse heading structure to **rank and categorise content**
- Malformed structure can hurt your position in search results

#### Valid HTML
- Incorrect structure may produce **technically invalid HTML**
- Browsers will try to guess your intent — and may get it wrong

---

### Quick rules

- One `<h1>` per page
- Never skip heading levels (e.g. `h1` → `h3`)
- Multiple headings at the same level are fine within sections
- Use CSS for font size — not heading level

## Presentational vs Semantic HTML

### The core difference

| | Presentational HTML | Semantic HTML |
|---|---|---|
| **Focus** | Appearance and style | Meaning and structure |
| **Status** | Deprecated — avoid | Recommended modern practice |
| **Styling** | Done in HTML | Done in CSS |
| **Accessibility** | Poor | Good |
| **Maintainability** | Hard | Easy |

---

### Deprecated presentational elements (avoid these)

#### `<font>` — sets font size and colour
```html
<!-- ⚠️ deprecated — don't use -->
<font size="5" color="blue">This text is blue and large.</font>
```
- `size` range: `1` (smallest) to `7` (largest), default is `3`
- Use CSS `color` and `font-size` instead

---

#### `<center>` — horizontally centres content
```html
<!-- ⚠️ deprecated — don't use -->
<center>
  This text is centered.
  <p>HTML is awesome.</p>
</center>
```
- Use CSS `text-align: center` instead

---

#### `<big>` — makes text one level larger
```html
<!-- ⚠️ deprecated — don't use -->
<p>Normal text. <big>This text is larger.</big></p>
```
- Use CSS `font-size` instead

---

### Semantic HTML elements (use these)

Describe the **purpose** of the content — easy to read, understand, and maintain:

| Element | Purpose |
|---|---|
| `<header>` | Header of the document or section |
| `<nav>` | Section containing navigation links |
| `<main>` | Main content of the page |
| `<section>` | Groups related content |
| `<article>` | Self-contained piece of content |
| `<figure>` | Illustrations, diagrams, images |
| `<footer>` | Bottom of the document or section |

```html
<!-- ✅ semantic — clear structure and purpose -->
<header>
  <nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Products</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

---

### Why semantic HTML is recommended

- **Accessibility** — screen readers use semantic elements to describe page content
- **SEO** — search engines better understand and rank pages with clear structure
- **Maintainability** — developers can instantly understand the purpose of each section
- **Separation of concerns** — structure in HTML, styling in CSS

## `<em>` vs `<i>` — Emphasis vs Idiomatic Text

### The core difference

| | `<i>` (idiomatic text) | `<em>` (emphasis) |
|---|---|---|
| **Original purpose** | Display text in italics (presentational) | Semantic emphasis |
| **Modern use** | Text that is *different* from surrounding content | Text that is *important* compared to surrounding content |
| **Conveys importance** | No | Yes |
| **Affects meaning** | No | Yes — changes how the sentence is understood |
| **Screen readers** | Treated as visually different | Announced with added stress |

---

### `<i>` — idiomatic text

Used for text that is somehow **different** from the surrounding text, but not necessarily important:

- Foreign or idiomatic phrases
- Technical terms
- Alternative voice or mood
- Thoughts

```html
<!-- foreign language phrase -->
<p>There is a certain <i lang="fr">je ne sais quoi</i> in the air.</p>

<!-- technical term -->
<p>The process is known as <i>photosynthesis</i>.</p>
```

> The `lang` attribute specifies the language of the content inside `<i>`.

---

### `<em>` — emphasis

Used when a word or phrase requires **special emphasis** that changes the meaning of the sentence. Usually limited to a few words:

```html
<p>Never give up on <em>your</em> dreams.</p>
```

> Stressing *your* changes the meaning — it's about your dreams specifically, not someone else's.

---

### When to use neither — use CSS instead

If the text has **no special purpose or meaning** and you just want it to look italic, use CSS:

```html
<!-- ⚠️ avoid — using <i> or <em> for pure styling -->
<p><i>This is just styled text with no special meaning.</i></p>

<!-- ✅ correct — use CSS for presentational italics -->
<p class="stylised">This is just styled text with no special meaning.</p>
```

```css
.stylised {
  font-style: italic;
}
```

---

### Quick decision guide

```
Is the text a foreign phrase, technical term, or alternative voice?
  → use <i>

Does the text need emphasis that changes the meaning of the sentence?
  → use <em>

Do you just want italic styling with no semantic purpose?
  → use CSS font-style: italic
```

## `<strong>` vs `<b>` — Strong Importance vs Bring Attention To

### The core difference

| | `<b>` (bring attention to) | `<strong>` (strong importance) |
|---|---|---|
| **Purpose** | Draw attention to text | Convey importance or urgency |
| **Semantic meaning** | No — purely attention | Yes — signals criticality |
| **Default style** | Bold | Bold |
| **Screen readers** | No special announcement | Announced with added importance |

> Both look the same visually — the difference is in **meaning**, not appearance.

---

### `<b>` — bring attention to

Used to highlight text that should stand out, but **without implying it is critical**:

- Keywords in summaries
- Product names in reviews
- Key terms in prose

```html
<p>
  We tested the <b>SuperSound 3000</b> for audio quality,
  the <b>QuickCharge Pro</b> for fast charging, and the
  <b>EcoClean Vacuum</b> for cleaning.
</p>
```

---

### `<strong>` — strong importance

Used for text that is **crucial, urgent, or serious** — where the meaning would suffer without emphasis:

```html
<p>
  <strong>Warning:</strong> This product may cause allergic reactions.
</p>
```

---

### When to use neither — use CSS instead

If you just want bold text with no semantic purpose, use CSS:

```html
<!-- ⚠️ avoid — using <b> or <strong> for pure styling -->
<p><b>This is just visually bold text.</b></p>

<!-- ✅ correct — use CSS for presentational bold -->
<p class="highlight">This is just visually bold text.</p>
```

```css
.highlight {
  font-weight: bold;
}
```

---

### Quick decision guide

```
Is the text a keyword, product name, or term worth noticing?
  → use <b>

Is the text a warning, critical instruction, or urgent information?
  → use <strong>

Do you just want bold styling with no semantic purpose?
  → use CSS font-weight: bold
```

## Description Lists in HTML

### What is a description list

- Used to present **key-value pairs** — a term/label and its related information
- Perfect for glossaries, dictionaries, FAQs, recipes, product specs, and metadata
- Any situation where one piece of information **labels** another

---

### The 3 elements

| Element | Role |
|---|---|
| `<dl>` | **Description list** — container for the entire list |
| `<dt>` | **Description term** — the label or key |
| `<dd>` | **Description details** — the value, definition, or related info |

---

### Basic syntax

```html
<dl>
  <dt>Term</dt>
  <dd>Details or definition for the term</dd>
</dl>
```

> By default, `<dd>` is indented to the right to visually separate it from `<dt>`.

---

### Example — glossary

```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>

  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>

  <dt>JS</dt>
  <dd>JavaScript</dd>
</dl>
```

---

### Example — recipe ingredients

```html
<dl>
  <dt>Flour</dt>
  <dd>2 cups</dd>

  <dt>Sugar</dt>
  <dd>1/2 cup</dd>

  <dt>Vegetable Oil</dt>
  <dd>2 tablespoons</dd>
</dl>
```

---

### When to use description lists

Use a `<dl>` whenever you have content in **key-value pair format**:

| Use case | Key (`<dt>`) | Value (`<dd>`) |
|---|---|---|
| Glossary / dictionary | Term | Definition |
| Recipe | Ingredient | Amount |
| Product specs | Spec name | Spec value |
| FAQ | Question | Answer |
| Contact info | Label (e.g. Phone) | Value |
| Metadata | Property name | Property value |

---

### Quick rule

```
Do you have two related pieces of information where one labels the other?
  → use a description list <dl>
```

## Block and Inline Quotes in HTML

### Two types of quotes

| | `<blockquote>` | `<q>` |
|---|---|---|
| **Use for** | Extended quotations from another source | Short inline quotations within a paragraph |
| **Display** | Indented block — visually separate from content | Inline — part of the surrounding text |
| **Quotation marks** | Must be written manually if needed | Added automatically by most browsers |
| **`cite` attribute** | Yes | Yes |

---

### `<blockquote>` — block quotation

For **long, extended quotes** from another source:

```html
<blockquote cite="https://www.example.com/source">
  "Can you imagine what it would be like to be a successful developer?"
</blockquote>
```

#### Multiple paragraphs in one block quote

```html
<blockquote cite="https://www.example.com/source">
  <p>Build your projects. Show them to your friends.</p>
  <p>Build your network. Help the people you meet along the way.</p>
  <p>It is not too late. Life is long.</p>
</blockquote>
```

> Wrapping paragraphs inside one `<blockquote>` keeps them as part of the same quotation.

---

### The `cite` attribute vs the `<cite>` element

These are two different things:

| | `cite` attribute | `<cite>` element |
|---|---|---|
| **Type** | HTML attribute | HTML element |
| **Used on** | `<blockquote>`, `<q>` | Standalone — wraps the title of a work |
| **Visible to user** | No — works behind the scenes | Yes — displayed on the page |
| **Purpose** | Gives screen readers and search engines source info | Marks up the title of a book, article, film, song, etc. |

#### Attributing a source visually with `<cite>`

```html
<div>
  <blockquote cite="https://www.example.com/source">
    Can you imagine what it would be like to be a successful developer?
  </blockquote>
  <p>—Quincy Larson, <cite>How to Learn to Code and Get a Developer Job.</cite></p>
</div>
```

---

### `<q>` — inline quotation

For **short quotes** that sit within a larger paragraph:

```html
<p>
  As Quincy Larson said,
  <q cite="https://www.example.com/source">Momentum is everything.</q>
</p>
```

> Most modern browsers automatically add quotation marks around `<q>` content.

---

### Quick decision guide

```
Is the quote long and from an external source?
  → use <blockquote>

Is the quote short and part of an existing paragraph?
  → use <q>

Do you want to visually credit the source or title of a work?
  → use <cite> element

Do you want to provide source info to screen readers and search engines only?
  → use the cite attribute
```

## Abbreviations in HTML

### Types of abbreviations

| Type | Definition | Pronounced | Example |
|---|---|---|---|
| **Acronym** | Letters form a pronounceable word | As a word | `GUI` → Graphical User Interface |
| **Initialism** | Letters spell out individually | Letter by letter | `HTML` → HyperText Markup Language |

> Both are types of abbreviations — the distinction is in how they are spoken.

---

### The `<abbr>` element

Used to mark up abbreviations, acronyms, and initialisms in HTML:

```html
<p><abbr>HTML</abbr> is the foundation of the web.</p>
```

> Without any attributes, `<abbr>` provides context behind the scenes but looks like normal text.

---

### The `title` attribute

Optional — provides the full expanded form as a **tooltip** on hover:

```html
<p>
  <abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.
</p>
```

- Value must be a **human-readable** description of the abbreviation
- Most browsers display a **dotted underline** or **small caps** when `title` is present
- Hovering over the element shows the full form as a tooltip

---

### More examples

```html
<p>
  The <abbr title="Graphical User Interface">GUI</abbr> makes software easier to use.
</p>

<p>
  She has a <abbr title="Doctor of Philosophy">PhD</abbr> in computer science.
</p>

<p>
  We use <abbr title="Cascading Style Sheets">CSS</abbr> to style web pages.
</p>
```

---

### When to use `<abbr>`

- When the abbreviation might be **unclear** to the reader
- When it needs **additional context** to be understood
- When it appears **for the first time** — always explain the full meaning on first use

> You don't need to wrap every abbreviation — use your judgement to keep text clear without cluttering it.

## Displaying Addresses in HTML

### The `<address>` element

- A **semantic element** for representing contact information
- Use instead of a generic `<div>` for contact sections
- Versatile — works for business pages, author pages, personal sites, and more

---

### Full example

```html
<address>
  <h2>Company Name</h2>
  <p>
    1234 Elm Street<br />
    Springfield, IL 62701<br />
    United States
  </p>
  <p>Phone: <a href="tel:+15555555555">+1 (555) 555-5555</a></p>
  <p>Email: <a href="mailto:contact@company.com">contact@company.com</a></p>
</address>
```

---

### Key elements used inside `<address>`

#### `<br />` — line break
Used to separate lines within a physical address without creating a new paragraph:

```html
<p>
  1234 Elm Street<br />
  Springfield, IL 62701<br />
  United States
</p>
```

#### `tel:` link — clickable phone number
Creates a link that initiates a phone call on supported devices:

```html
<a href="tel:+15555555555">+1 (555) 555-5555</a>
```

#### `mailto:` link — clickable email address
Opens the user's default email client with a new message:

```html
<a href="mailto:contact@company.com">contact@company.com</a>
```

> ⚠️ `mailto:` links are often associated with spam — use with caution.

---

### Why use `<address>` over `<div>`

| | `<div>` | `<address>` |
|---|---|---|
| **Semantic meaning** | None | Clearly marks contact information |
| **Accessibility** | Screen readers treat it as generic content | Screen readers identify it as contact info |
| **SEO** | No signal | Helps search engines understand the content |

## Displaying Times and Dates in HTML

### The `<time>` element

- Used to represent a **specific moment in time**
- The `datetime` attribute translates it into a **machine-readable format**
- Helps with search engine results and browser processing of date/time info

---

### The `datetime` attribute

The value must be one of:

| Format | Example |
|---|---|
| Valid year | `2024` |
| Valid month | `2024-06` |
| Valid date | `2024-06-15` |
| Valid time | `20:00` |
| Date + time (ISO 8601) | `2024-06-15T15:00` |
| Duration | `PT2H30M` (2 hours 30 min) |

---

### Examples

#### Time only

```html
<p>The reservations are for <time datetime="20:00">20:00</time>.</p>
```

#### Date + time (ISO 8601)

```html
<p>The graduation will be on <time datetime="2024-06-15T15:00">June 15</time>.</p>
```

#### ISO 8601 format breakdown

```
2024  -  06  -  15  T  15:00
 │        │      │  │    │
year   month   day  │   time (15:00 = 3 PM)
                    │
             separator between date and time
```

---

### Why use `<time>`

- Helps **search engines** understand event dates and publication times
- Allows **browsers** to process date/time info more effectively
- Improves **accessibility** for screen readers

---

### When to use `<time>`

- Events and appointments
- Publication dates
- Schedules and reservations

```html
<!-- event -->
<p>The concert starts at <time datetime="2024-09-21T19:30">7:30 PM on September 21</time>.</p>

<!-- publication date -->
<p>Published on <time datetime="2024-01-10">January 10, 2024</time>.</p>
```

## Superscript and Subscript in HTML

### The two elements

| Element | Name | Position | Use for |
|---|---|---|---|
| `<sup>` | Superscript | **Above** the normal text line | Exponents, abbreviations, ordinal numbers |
| `<sub>` | Subscript | **Below** the normal text line | Chemical formulas, footnotes, variable subscripts |

---

### `<sup>` — superscript

Text displayed **raised** above the baseline, in smaller size:

#### Exponents

```html
<p>2<sup>2</sup> (2 squared) is 4.</p>
<p>The speed of light is approximately 3 × 10<sup>8</sup> m/s.</p>
```

#### Superior lettering (abbreviations)

```html
<p>Monseigneur is often written as <strong>M<sup>gr</sup></strong>.</p>
```

#### Ordinal numbers

```html
<p>She finished in 1<sup>st</sup> place.</p>
<p>It's on the 2<sup>nd</sup> floor.</p>
```

---

### `<sub>` — subscript

Text displayed **lowered** below the baseline, in smaller size:

#### Chemical formulas

```html
<p>CO<sub>2</sub></p>               <!-- Carbon dioxide -->
<p>H<sub>2</sub>O</p>              <!-- Water -->
<p>H<sub>2</sub>SO<sub>4</sub></p> <!-- Sulphuric acid -->
```

#### Footnotes

```html
<p>This claim is disputed.<sub>1</sub></p>
```

#### Variable subscripts (maths)

```html
<p>The variable x<sub>1</sub> represents the first value.</p>
```

---

### Important rule

Both elements should only be used for **typographical reasons** — when the raised or lowered text is part of the meaning (maths, chemistry, abbreviations).

```
Do you need raised/lowered text for semantic reasons (exponents, formulas)?
  → use <sup> or <sub>

Do you just want visually raised/lowered text for styling?
  → use CSS vertical-align and font-size
```

## Representing Code in HTML

### The two elements

| Element | Purpose | Displays |
|---|---|---|
| `<code>` | Short inline code snippets | Monospaced font, inline |
| `<pre>` | Preformatted text block | Preserves whitespace and indentation exactly as written |

---

### `<code>` — inline code

For **short, single-line** code snippets within text:

```html
<p>
  To set the text color to blue in CSS, use the following code:
  <code>color: blue;</code>
</p>
```

- Browser applies **monospaced font** by default
- Communicates to the browser that the content is a code snippet

---

### `<pre>` + `<code>` — multi-line code blocks

For **longer, multi-line** code snippets:

```html
<pre>
  <code>
    body {
      color: red;
    }
  </code>
</pre>
```

> ⚠️ `<pre>` preserves **all whitespace and indentation** exactly as written in the HTML — be mindful of spacing.

---

### More examples

#### Inline — referencing an HTML element

```html
<p>Use the <code>&lt;img&gt;</code> element to add images to your page.</p>
```

#### Block — JavaScript function

```html
<pre>
  <code>
    function greet(name) {
      return "Hello, " + name;
    }
  </code>
</pre>
```

---

### Quick decision guide

```
Is it a short snippet within a sentence?
  → use <code>

Is it multiple lines that need preserved formatting?
  → use <pre> wrapping <code>
```

## The `<u>`, `<s>`, and `<ruby>` Elements

### Quick overview

| Element | Name | Purpose |
|---|---|---|
| `<u>` | Unarticulated annotation | Marks text with non-textual annotation (e.g. spelling errors) |
| `<s>` | Strikethrough | Marks text that is no longer accurate or relevant |
| `<ruby>` | Ruby | Shows small annotation text above/below main text (e.g. pronunciation) |

---

### `<u>` — unarticulated annotation

Used for inline text that has **non-textual annotation** applied — most commonly spelling errors:

```html
<p>
  You can use this element to highlight
  <u>inccccort</u> <u>spling</u> <u>issses</u>.
</p>
```

- Default style: **black underline** beneath the text
- In HTML4 it was used for visual underlining — in **HTML5 it is semantic only**

> To underline text for styling purposes only, use CSS `text-decoration: underline` instead.

---

### `<s>` — strikethrough

Used when text is **no longer accurate or relevant**:

```html
<p><s>Tomorrow's hike will be meeting at noon.</s></p>
<p>Due to unforeseen weather conditions, the hike has been canceled.</p>
```

- Default style: **horizontal line through** the text
- Should **not** be used to show document edits or tracked changes

> For document changes use `<del>` (deleted text) and `<ins>` (inserted text) instead.

---

### `<ruby>` — ruby annotation

Shows **small annotation text** above or below the main text. Most commonly used for pronunciation of East Asian characters:

```html
<ruby>
  明日
  <rp>(</rp>
  <rt>Ashita</rt>
  <rp>)</rp>
</ruby>
```

#### Elements used with `<ruby>`

| Element | Name | Purpose |
|---|---|---|
| `<rt>` | Ruby text | The annotation text — pronunciation or translation |
| `<rp>` | Ruby fallback parenthesis | Shown as fallback in browsers that don't support ruby |

---

### Key rules

```
Need to flag a spelling error or non-textual annotation?
  → use <u>

Need to show text that is no longer accurate or relevant?
  → use <s>

Need to show document edits (additions/deletions)?
  → use <ins> and <del> instead of <s>

Need to add pronunciation or translation above East Asian characters?
  → use <ruby> with <rt> and <rp>

Just want visual underlining or strikethrough for styling?
  → use CSS text-decoration
```
