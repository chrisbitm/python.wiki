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

This applies borders to the table, table headers, and table cells.

---

## Border Collapse

Without additional styling, adjacent borders may appear doubled.

Example:

```css
table,
th,
td {
    border: 1px solid black;
}
```

This can create the appearance of multiple borders between neighboring cells.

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

This is the most common approach when styling tables because it produces a cleaner appearance.

---

## Border Collapse vs Separate Borders

The `border-collapse` property controls how adjacent table borders are displayed.

### Collapse

```css
table {
    border-collapse: collapse;
}
```

Adjacent borders are merged into a single border.

Example:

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

This typically results in a cleaner appearance.

---

### Separate

```css
table {
    border-collapse: separate;
}
```

Each cell maintains its own border.

Example:

```css
table {
    border-collapse: separate;
}

table,
th,
td {
    border: 1px solid black;
}
```

This may cause adjacent borders to appear thicker where cells meet.

---

### Default Behavior

The default value is:

```css
border-collapse: separate;
```

Most developers prefer:

```css
border-collapse: collapse;
```

for data tables.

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

| Width | Value |
|--------|--------|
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

The `border-radius` property affects the outer corners of the table.

Depending on the browser and table styling, rounded corners may not always appear as expected when using:

```css
border-collapse: collapse;
```

More advanced table designs may require additional styling to display rounded corners properly.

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

Padding improves readability by creating space between cell content and borders.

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
- The `border-collapse` property applies only to the `<table>` element.
- Padding improves spacing within table cells.
- Modern websites often use subtle borders to improve readability.

---

## Related Articles

- [[HTML Tables]]
- [[CSS Borders]]
- [[CSS Border Styles]]
- [[CSS Border Colors]]
- [[CSS Border Radius]]
- [[CSS Colors]]
- [[CSS Background Colors]]
- [[CSS Padding]]