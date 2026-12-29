# Tables

[Back to index](../../README.md)

## Contents

- [HTML Tables](#html-tables)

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
