# CSS Table Borders

The `border` property adds visible borders around HTML tables and table cells.

Borders help separate data into rows and columns, making tables easier to read and understand.

---

## Basic Table Border

The following example applies a border to the table element.

```css
table {
    border: 1px solid black;
}
```

This creates a solid black border around the table.

---

## Borders Around Cells

Applying a border to the table alone does not add borders around individual cells.

To add borders to table cells:

```css
table,
th,
td {
    border: 1px solid black;
}
```

### Example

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
</table>
```

```css
table,
th,
td {
    border: 1px solid black;
}
```

---

## Border Collapse

Without additional styling, borders may appear doubled.

Example:

```css
table,
th,
td {
    border: 1px solid black;
}
```

This can produce:

```text
|| Cell ||
```

appearance between cells.

---

## Using border-collapse

The `border-collapse` property merges adjacent borders into a single border.

```css
table {
    border-collapse: collapse;
}

table,
th,
td {
    border: 1px solid black;
}
```

This is the most common approach when styling tables.

---

## Border Width

The border thickness can be adjusted.

```css
table,
th,
td {
    border: 3px solid black;
}
```

### Common Values

| Width | Example |
|---------|---------|
| Thin | `1px` |
| Medium | `3px` |
| Thick | `5px` |

---

## Border Styles

CSS supports multiple border styles.

```css
table,
th,
td {
    border: 2px dashed black;
}
```

### Common Border Styles

| Style | Description |
|----------|----------|
| `solid` | Solid line |
| `dashed` | Dashed line |
| `dotted` | Dotted line |
| `double` | Double line |
| `groove` | Grooved border |
| `ridge` | Ridged border |

---

## Border Colors

Border colors can be customized.

```css
table,
th,
td {
    border: 1px solid blue;
}
```

### Using Hex Colors

```css
table,
th,
td {
    border: 1px solid #0000ff;
}
```

---

## Rounded Table Borders

The `border-radius` property creates rounded corners.

```css
table {
    border: 1px solid black;
    border-radius: 10px;
}
```

---

## Cell Padding

Padding adds space between cell content and borders.

```css
th,
td {
    padding: 10px;
}
```

Without padding:

```text
|John|
```

With padding:

```text
| John |
```

Tables are generally easier to read when padding is applied.

---

## Complete Example

### HTML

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

### CSS

```css
table {
    border-collapse: collapse;
}

table,
th,
td {
    border: 1px solid black;
}

th,
td {
    padding: 10px;
}
```

---

## Common Uses

Table borders are commonly used for:

- Reports
- Schedules
- Pricing tables
- Inventory lists
- Financial data
- Statistical information

---

## Best Practices

- Use `border-collapse: collapse` for cleaner borders.
- Add padding to improve readability.
- Keep border styles consistent throughout a website.
- Use colors that provide sufficient contrast.
- Avoid overly decorative borders that distract from the data.

---

## Notes

- Table borders are created using CSS.
- The `border` property controls width, style, and color.
- The `border-collapse` property is commonly used with tables.
- Padding improves spacing within table cells.
- Modern websites often use subtle borders to improve readability.

---

## Related Articles

- [[HTML Tables]]
- [[CSS Colors]]
- [[CSS Background Colors]]
- [[CSS Padding]]
- [[CSS Border Radius]]