# Tables

[Back to index](../../README.md)

## Contents

- [HTML Tables](#html-tables)
- [Accessible Tables — Best Practices](#accessible-tables--best-practices)

## HTML Tables

### What tables are for

- Displaying **tabular data** — structured information in rows and columns
- Examples: statistics, schedules, pricing, comparisons

> ⚠️ Do not use tables for page layout — use CSS Flexbox or Grid instead.

---

### Table element hierarchy

```
<table>
├── <thead>   — table header section
│   └── <tr>  — table row
│       └── <th>  — header cell
├── <tbody>   — table body section
│   └── <tr>  — table row
│       ├── <th>  — row header cell
│       └── <td>  — data cell
└── <tfoot>   — table footer section
    └── <tr>  — table row
        └── <th>  — footer cell
```

---

### Element reference

| Element | Name | Purpose |
|---|---|---|
| `<table>` | Table | Container for the entire table |
| `<thead>` | Table head | Groups the header rows |
| `<tbody>` | Table body | Groups the main data rows |
| `<tfoot>` | Table foot | Groups the footer rows (meta info, totals) |
| `<tr>` | Table row | A single row — used inside thead, tbody, tfoot |
| `<th>` | Table header | A header cell — labels a row or column |
| `<td>` | Table data | A data cell — contains the actual data |

---

### Minimal table example

```html
<table>
  <thead>
    <tr>
      <th>Title of this table</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>First Row</th>
      <td>First Data Cell</td>
    </tr>
    <tr>
      <th>Second Row</th>
      <td>Second Data Cell</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>Footer — publication date, author credits, or other meta info.</th>
    </tr>
  </tfoot>
</table>
```

---

### Real-world example — Bureau of Labor Statistics

```html
<table id="quickfacts">
  <thead>
    <tr>
      <th colspan="2">Quick Facts: Software Developers</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2023 Median Pay</th>
      <td>$130,160 per year<br />$62.58 per hour</td>
    </tr>
    <tr>
      <th>Typical Entry-Level Education</th>
      <td>Bachelor's degree</td>
    </tr>
    <tr>
      <th>Job Outlook, 2022-32</th>
      <td>25% (Much faster than average)</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>Source: U.S. Bureau of Labor Statistics</th>
    </tr>
  </tfoot>
</table>
```

> `colspan="2"` spans a cell across 2 columns.

---

### Tables — do and don't

| ✅ Use tables for | ⚠️ Do not use tables for |
|---|---|
| Statistical data | Page layout |
| Schedules and timetables | Positioning non-data elements |
| Pricing or comparison grids | Navigation menus |
| Structured key-value data | General content arrangement |

> For layout, use **CSS Flexbox** or **CSS Grid** instead.

## Accessible Tables — Best Practices

### Why accessibility matters for tables

Sighted users make visual associations between data and headers instantly. Screen reader users depend on **correct HTML structure** to make those same connections — it's the developer's responsibility to create them.

---

### 1. Use a `<caption>`

Gives the table a title so users — especially screen reader users — immediately understand its purpose.

Place `<caption>` **immediately after the opening `<table>` tag**:

```html
<table>
  <caption>Our Pets</caption>
  <!-- table content -->
</table>
```

> Screen readers announce the caption **before** reading the table content.

---

### 2. Use `<th>` for row and column headers

`<th>` defines a header cell — used at the start of a row or column to describe the data it contains:

```html
<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <th>Name</th>   <!-- column header -->
      <th>Age</th>    <!-- column header -->
      <th>Type</th>   <!-- column header -->
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Nora</th>   <!-- row header -->
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th>Gino</th>   <!-- row header -->
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>
```

---

### 3. Use the `scope` attribute

Explicitly tells screen readers whether a `<th>` is a **column header** or a **row header** — don't rely on the browser to guess:

| Value | Use for |
|---|---|
| `scope="col"` | Column headers |
| `scope="row"` | Row headers |

```html
<thead>
  <tr>
    <th scope="col">Name</th>
    <th scope="col">Age</th>
    <th scope="col">Type</th>
  </tr>
</thead>
<tbody>
  <tr>
    <th scope="row">Nora</th>
    <td>5</td>
    <td>Dog</td>
  </tr>
</tbody>
```

> When a header spans multiple cells (`rowspan`/`colspan`), `scope` applies to each spanned cell individually.

---

### 4. Keep table structure simple

Complex tables with headers spanning multiple rows or columns may not be interpreted correctly by all screen readers:

- **Flatten the table** as much as possible
- Avoid unnecessary `rowspan` and `colspan`
- Always ensure users can access the information even if their screen reader handles complex structures poorly

---

### 5. Cell width and height guidelines

| | Recommendation |
|---|---|
| **Cell width** | Use relative values (percentages) — avoid fixed pixel values |
| **Cell height** | Avoid defining it — lets users adjust text size freely |
| **Table width** | Let the browser determine it — reduces horizontal scrolling |

---

### Accessible table — full example

```html
<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Age</th>
      <th scope="col">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Nora</th>
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th scope="row">Gino</th>
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>
```

---

### Quick checklist

- [ ] `<caption>` placed immediately after `<table>`
- [ ] `<th>` used for all row and column headers
- [ ] `scope="col"` on column headers
- [ ] `scope="row"` on row headers
- [ ] Table structure kept as simple as possible
- [ ] Cell widths use relative values
- [ ] No fixed cell height defined
- [ ] Table width left to the browser
