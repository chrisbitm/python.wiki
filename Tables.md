# HTML Tables

HTML tables are used to display data in rows and columns.

Tables are commonly used for presenting structured information such as schedules, reports, pricing information, inventory lists, and statistics.

---

## Basic Table Structure

An HTML table consists of:

- A table (`<table>`)
- Table rows (`<tr>`)
- Table headers (`<th>`)
- Table cells (`<td>`)

Example:

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>John</td>
        <td>25</td>
    </tr>

    <tr>
        <td>Sarah</td>
        <td>30</td>
    </tr>
</table>
```

---

## Table Elements

| Element | Purpose |
|----------|----------|
| `<table>` | Defines a table. |
| `<tr>` | Defines a table row. |
| `<th>` | Defines a table header cell. |
| `<td>` | Defines a table data cell. |

---

## Basic Example

```html
<table>
    <tr>
        <th>Language</th>
        <th>Difficulty</th>
    </tr>

    <tr>
        <td>HTML</td>
        <td>Beginner</td>
    </tr>

    <tr>
        <td>CSS</td>
        <td>Beginner</td>
    </tr>

    <tr>
        <td>JavaScript</td>
        <td>Intermediate</td>
    </tr>
</table>
```

### Output

| Language | Difficulty |
|----------|----------|
| HTML | Beginner |
| CSS | Beginner |
| JavaScript | Intermediate |

---

## Table Rows

Rows are created using the `<tr>` element.

```html
<tr>
    <td>John</td>
    <td>25</td>
</tr>
```

Each `<tr>` element represents a single row within a table.

---

## Table Headers

Table headers are created using the `<th>` element.

```html
<tr>
    <th>Name</th>
    <th>Age</th>
</tr>
```

Browsers typically display header text in bold and centered by default.

---

## Table Cells

Table data is stored within `<td>` elements.

```html
<tr>
    <td>John</td>
    <td>25</td>
</tr>
```

Each `<td>` element represents a single data cell.

---

## Table Captions

The `<caption>` element provides a title or description for a table.

```html
<table>
    <caption>
        Employee Information
    </caption>

    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
</table>
```

Captions are typically displayed above the table.

---

## Column Span

The `colspan` attribute allows a cell to span multiple columns.

```html
<tr>
    <th colspan="2">
        Employee Information
    </th>
</tr>
```

The cell occupies two columns instead of one.

---

## Row Span

The `rowspan` attribute allows a cell to span multiple rows.

```html
<tr>
    <td rowspan="2">
        John
    </td>

    <td>Developer</td>
</tr>

<tr>
    <td>Designer</td>
</tr>
```

The "John" cell spans two rows.

---

## Table Sections

Large tables can be organized into logical sections.

| Element | Purpose |
|----------|----------|
| `<thead>` | Groups header rows. |
| `<tbody>` | Groups the main table data. |
| `<tfoot>` | Groups summary or footer rows. |

### Without Sections

```html
<table>
    <tr>
        <th>Month</th>
        <th>Sales</th>
    </tr>

    <tr>
        <td>January</td>
        <td>$100</td>
    </tr>

    <tr>
        <td>February</td>
        <td>$150</td>
    </tr>

    <tr>
        <td>Total</td>
        <td>$250</td>
    </tr>
</table>
```

This is perfectly valid HTML.

---

### With Sections

```html
<table>
    <thead>
        <tr>
            <th>Month</th>
            <th>Sales</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>January</td>
            <td>$100</td>
        </tr>

        <tr>
            <td>February</td>
            <td>$150</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total</td>
            <td>$250</td>
        </tr>
    </tfoot>
</table>
```

In this example:

- `<thead>` contains the table headers.
- `<tbody>` contains the primary table data.
- `<tfoot>` contains summary information.

The table sections do not replace `<tr>`, `<th>`, or `<td>`. Instead, they organize rows into logical groups.

---

## Why Use Table Sections?

Table sections provide several benefits:

- Improve readability and organization.
- Make large tables easier to maintain.
- Simplify CSS styling.
- Improve accessibility.
- Clearly separate headers, data, and summary content.

---

## Complete Example

```html
<table>
    <caption>
        Monthly Sales
    </caption>

    <thead>
        <tr>
            <th>Month</th>
            <th>Sales</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>January</td>
            <td>$1,250</td>
        </tr>

        <tr>
            <td>February</td>
            <td>$1,500</td>
        </tr>

        <tr>
            <td>March</td>
            <td>$1,750</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total</td>
            <td>$4,500</td>
        </tr>
    </tfoot>
</table>
```

---

## Common Uses

Tables are commonly used for:

- Financial reports
- Inventory lists
- Schedules
- Price comparisons
- Statistical data
- Product information

---

## Best Practices

- Use tables for tabular data only.
- Include descriptive table headers.
- Use captions when appropriate.
- Keep tables organized and easy to read.
- Use table sections for larger tables.
- Avoid using tables for page layout.

---

## Notes

- Tables organize information into rows and columns.
- Header cells use the `<th>` element.
- Data cells use the `<td>` element.
- Table sections help organize large tables.
- Modern page layouts are typically created using CSS rather than tables.

---

## Related Articles

- [[HTML Table Headers]]
- [[HTML Table Rows]]
- [[HTML Table Cells]]
- [[HTML Attributes]]
- [[HTML Block-Level vs Inline Elements]]