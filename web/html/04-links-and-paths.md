# Links and Paths

[Back to index](../../README.md)

## Contents

- [The `target` Attribute in HTML](#the-target-attribute-in-html)
- [Absolute vs Relative Paths](#absolute-vs-relative-paths)
- [Path Syntax — Slashes, Single Dot, and Double Dot](#path-syntax--slashes-single-dot-and-double-dot)
- [Link States in HTML & CSS](#link-states-in-html--css)

## The `target` Attribute in HTML

### What is the `target` attribute

- Used on `<a>` (anchor) elements
- Tells the browser **where to open the linked URL**
- Every value is preceded by an **underscore**

```html
<a href="https://freecodecamp.org" target="_blank">Visit freeCodeCamp</a>
```

---

### The 4 main values

| Value | Behaviour |
|---|---|
| `_self` | Opens in the **current tab/window** (default) |
| `_blank` | Opens in a **new tab** (or new window, depending on browser settings) |
| `_parent` | Opens in the **parent browsing context** (e.g. the page containing an iframe) |
| `_top` | Opens in the **top-most browsing context** — always the full browser tab/window |

---

### Examples

```html
<!-- default behaviour — opens in the same tab -->
<a href="/about" target="_self">About</a>

<!-- opens in a new tab -->
<a href="https://freecodecamp.org" target="_blank">Visit freeCodeCamp</a>

<!-- inside an iframe — opens in the parent page's tab -->
<a href="https://example.com" target="_parent">Open in parent</a>

<!-- inside nested iframes — always opens in the full browser tab -->
<a href="https://example.com" target="_top">Break out of all frames</a>
```

---

### `_parent` vs `_top`

Both are relevant when working with **embedded iframes**:

| Value | Opens in |
|---|---|
| `_parent` | The immediate parent of the current frame |
| `_top` | The outermost browser tab/window — ignores all nesting |

```
Page (tab)
└── iframe
    └── nested iframe
          └── <a target="_parent"> → opens in outer iframe
          └── <a target="_top">   → opens in the page tab
```

---

### Experimental: `_unfencedTop`

- Used for the experimental **FencedFrame API**
- Not yet relevant for general web development

---

### Best practice

Choosing the right `target` value is important for **controlling user navigation** — especially when your page contains embedded frames or links to external sites.

## Absolute vs Relative Paths

### What is a path

- A string that specifies the **location of a file or directory** in a file system
- Used to link to images, stylesheets, scripts, and other pages

---

### Absolute path

A **complete location** of a file, starting from the root directory down to the filename:

```html
<a href="/Users/user/Desktop/fCC/pages/about.html">About Page</a>
```

```
root → Users → user → Desktop → fCC → pages → about.html
```

---

### Absolute URL

A **complete web address** including protocol and domain name:

```html
<a href="https://design-style-guide.freecodecamp.org/img/fcc_secondary_small.svg">
  View fCC Logo
</a>
```

| Part | Example |
|---|---|
| Protocol | `https` |
| Domain | `design-style-guide.freecodecamp.org` |
| Filename | `fcc_secondary_small.svg` |

#### How it looks in the browser address bar

```
file:///Users/user/Desktop/fCC/pages/about.html
         └── protocol  └── path           └── filename + extension
```

---

### Relative path

Specifies the location of a file **relative to the current file's directory**. No protocol or domain needed:

```html
<!-- about.html and contact.html are in the same folder -->
<a href="about.html">About Page</a>
```

#### Common relative path patterns

```html
<!-- same folder -->
<a href="about.html">About</a>

<!-- subfolder -->
<a href="pages/about.html">About</a>

<!-- one folder up -->
<a href="../about.html">About</a>

<!-- from root of the site -->
<a href="/pages/about.html">About</a>
```

---

### Absolute path vs Absolute URL vs Relative path

| | Absolute path | Absolute URL | Relative path |
|---|---|---|---|
| **Includes protocol** | No (local) | Yes (`https`, `http`, `file`) | No |
| **Includes domain** | No | Yes | No |
| **Best used for** | Local machine resources | External websites | Internal links within the same site |

---

### When to use each

- **Absolute path** — referencing a resource from a fixed location or root directory
- **Absolute URL** — linking to a resource on an **external website**
- **Relative path** — linking to resources **within the same website**
- **Relative path** — keeping code **cleaner and easier to maintain**
- **Relative path** — **local testing** without an internet connection

## Path Syntax — Slashes, Single Dot, and Double Dot

### The 3 key syntaxes

| Syntax | Name | Meaning |
|---|---|---|
| `/` or `\` | Path separator | Separates folder and file names in a path |
| `.` | Single dot | The **current** directory |
| `..` | Double dot | The **parent** directory (one level up) |

> The slash used depends on the OS — `/` on Mac/Linux, `\` on Windows.

---

### The slash `/` — path separator

Tells the computer where one folder or file name ends and the next begins:

```
naomis-files/         → a directory called "naomis-files"
naomis/files/         → a directory called "files" inside "naomis"
```

---

### Single dot `.` — current directory

Points to the folder the current file is in. Commonly used to make clear a path is **relative**:

```html
<script src="./script.js"></script>
<img src="./logo.png" />
```

---

### Double dot `..` — parent directory

Moves **one level up** in the directory tree. Used to access files outside the current folder:

```html
<link rel="stylesheet" href="../styles.css" />
```

---

### Practical example

Given this file structure:

```
my-app/
├─ public/
│  ├─ favicon.ico
│  └─ index.html   ← you are here
└─ src/
   ├─ index.css
   └─ index.js
```

| Goal | Path | Explanation |
|---|---|---|
| Load `favicon.ico` (same folder) | `./favicon.ico` | `.` = current folder (`public/`) |
| Load `index.css` (different folder) | `../src/index.css` | `..` = go up to `my-app/`, then into `src/` |

```html
<!-- favicon — same directory -->
<link rel="icon" href="./favicon.ico" />

<!-- stylesheet — parent directory, then into src/ -->
<link rel="stylesheet" href="../src/index.css" />
```

---

### Quick reference

```
./file.txt         → file in the current folder
../file.txt        → file one level up
../../file.txt     → file two levels up
../other/file.txt  → up one level, then into "other" folder
```

## Link States in HTML & CSS

### What are link states

- Links can be in **5 different states** depending on user interaction
- Each state can be styled differently with CSS using **pseudo-classes**
- They give users visual feedback about links they have or haven't visited

---

### The 5 link states

| State | Pseudo-class | When it applies | Default browser style |
|---|---|---|---|
| Default | `:link` | Link not yet visited or interacted with | Blue |
| Visited | `:visited` | User has already visited the linked page | Purple |
| Hover | `:hover` | Cursor is hovering over the link | — |
| Focus | `:focus` | Link is focused (e.g. via `Tab` key) | — |
| Active | `:active` | Link is being clicked | — |

---

### CSS examples for each state

```css
/* not yet visited */
a:link {
  color: blue;
}

/* already visited */
a:visited {
  color: brown;
}

/* cursor hovering over the link */
a:hover {
  color: red;
}

/* focused via keyboard (Tab key) */
a:focus {
  color: green;
}

/* being clicked */
a:active {
  color: black;
}
```

---

### ⚠️ Required order in CSS

Link states must be written in this exact order to work correctly:

```
1. :link
2. :visited
3. :hover
4. :focus
5. :active
```

> Mnemonic: **L**o**V**e **H**ates **F**ear and **A**nger — **L**ink, **V**isited, **H**over, **F**ocus, **A**ctive

---

### Why link states matter

- `:visited` — helps users know which pages they have already read
- `:hover` — confirms the element is clickable before the user commits to clicking
- `:focus` — essential for **keyboard navigation** and accessibility
- `:active` — gives immediate feedback that a click has been registered
