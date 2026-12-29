# Validation and DevTools

[Back to index](../../README.md)

## Contents

- [HTML Validators](#html-validators)
- [DOM Inspector and DevTools for Debugging](#dom-inspector-and-devtools-for-debugging)

## HTML Validators

### Why validation matters

- HTML is **forgiving** — browsers try to render code even with errors
- A missing closing tag may still render, but can cause **unexpected behaviour**

#### Example of a silent error

```html
<!-- missing closing </h2> tag -->
<h2>Subheading 3
<p>This paragraph renders as an h2 — not the intended result.</p>
```

> The browser's parsing algorithm fills in the gap, but not always the way you intended.

---

### What is an HTML validator

- A tool that checks your HTML against **official HTML specifications**
- Identifies **errors and warnings** in your code
- Ensures your pages are **correctly structured** and compliant with web standards

---

### Who benefits from validation

- **You** — catch bugs before they cause visual or functional issues
- **Teammates** — easier to review and understand clean, valid code
- **Open-source contributors** — consistent, standards-compliant codebase

---

### Recommended validators

#### W3C Markup Validation Service
The most widely accepted HTML validator:

```
https://validator.w3.org
```

1. Visit the site
2. Click **Validate by Direct Input**
3. Paste your HTML code
4. Click **Check**
5. Review the list of errors and warnings

---

#### JSON Formatter HTML Validator

```
https://jsonformatter.org
```

1. Paste your HTML into the editor
2. Click **Validate**
3. Review any errors shown

---

### Common errors validators catch

- Missing closing tags
- Incorrect nesting of elements
- Deprecated elements or attributes
- Missing required attributes (e.g. `alt` on `<img>`)
- Incorrect document structure (e.g. elements outside `<body>`)

---

### Quick habit

> Always run your HTML through a validator before considering a project complete — it takes seconds and can save hours of debugging.

## DOM Inspector and DevTools for Debugging

### Key concepts

| Term | Definition |
|---|---|
| **Bug** | An issue that causes a program to not work as expected |
| **Debugging** | The process of finding and fixing bugs |
| **DOM** | Document Object Model — a tree-like structure representing all elements on a page |
| **DOM Inspector** | Tool to inspect and explore the HTML structure of a page |
| **DevTools** | Browser tools to inspect and debug HTML, CSS, and JavaScript |

---

### How to open DevTools

| Method | Shortcut |
|---|---|
| Right-click on the page | Select **Inspect** |
| PC keyboard | `Ctrl` + `Shift` + `I` |
| Mac keyboard | `Cmd` + `Option` + `I` |

---

### Key DevTools tabs

| Tab | Purpose |
|---|---|
| **Elements** | Shows the full HTML structure of the page (DOM inspector) |
| **Console** | Shows errors, warnings, and logs occurring on the page |

---

### Example — debugging a broken link

```html
<!-- bug: typo in the URL — /larn instead of /learn -->
<a href="https://www.freecodecamp.org/larn/">freeCodeCamp curriculum</a>
```

#### Debugging steps

1. Click the link → lands on a **404 page** (page not found)
2. Open DevTools → go to the **Console** tab
3. Look for the **404 error message** — it shows `/larn` as the failing URL
4. Go to the **Elements** tab → inspect the `href` attribute
5. Spot the typo: `/larn` → fix to `/learn`

```html
<!-- fixed -->
<a href="https://www.freecodecamp.org/learn/">freeCodeCamp curriculum</a>
```

---

### What a 404 error means

- The server **cannot find the requested page**
- Common causes: typo in the URL, moved or deleted page, incorrect path

---

### Quick debugging habit

```
Something not working as expected?
  1. Open DevTools (Ctrl/Cmd + Shift + I)
  2. Check the Console tab for errors
  3. Check the Elements tab for incorrect HTML
  4. Fix the issue and verify in the preview
```
