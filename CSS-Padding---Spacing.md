# CSS Table Padding & Spacing

CSS padding and spacing properties control the amount of space within table cells and between table borders.

Proper spacing improves readability and makes tabular data easier to understand.

---

## Cell Padding

The `padding` property adds space between the content of a cell and its border.

### Example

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

Padding creates breathing room around cell content.

---

## Applying Different Padding Values

Padding can be applied individually to each side of a cell.

```css
th,
td {
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 10px;
    padding-left: 20px;
}
```

---

## Shorthand Padding

Padding can be specified using shorthand notation.

### Equal Padding

```css
th,
td {
    padding: 10px;
}
```

All four sides receive 10 pixels of padding.

---

### Vertical and Horizontal Padding

```css
th,
td {
    padding: 10px 20px;
}
```

- Top and bottom: 10px
- Left and right: 20px

---

### Four-Sided Padding

```css
th,
td {
    padding: 5px 10px 15px 20px;
}
```

Order:

```text
Top
Right
Bottom
Left
```

---

## Table Border Spacing

The `border-spacing` property controls the distance between table cells.

```css
table {
    border-spacing: 10px;
}
```

This adds 10 pixels of space between each cell.

---

## Border Spacing Example

```css
table {
    border-spacing: 15px;
}
```

This creates visible gaps between neighboring cells.

---

## Horizontal and Vertical Spacing

Different horizontal and vertical spacing values can be specified.

```css
table {
    border-spacing: 10px 20px;
}
```

Where:

- Horizontal spacing = 10px
- Vertical spacing = 20px

---

## Border Collapse and Border Spacing

The `border-spacing` property works only when:

```css
table {
    border-collapse: separate;
}
```

Example:

```css
table {
    border-collapse: separate;
    border-spacing: 10px;
}
```

If the table uses:

```css
table {
    border-collapse: collapse;
}
```

the `border-spacing` property has no effect.

---

## Padding vs Border Spacing

### Padding

```css
td {
    padding: 10px;
}
```

Controls space **inside** a cell.

```text
| John |
```

---

### Border Spacing

```css
table {
    border-spacing: 10px;
}
```

Controls space **between** cells.

```text
| John |     | Sarah |
```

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
    border-collapse: separate;
    border-spacing: 10px;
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

Padding and spacing are commonly used for:

- Reports
- Dashboards
- Product comparisons
- Schedules
- Financial statements
- Statistical tables

---

## Best Practices

- Apply padding to improve readability.
- Use consistent spacing throughout a website.
- Avoid excessive spacing that wastes screen space.
- Use `border-spacing` only when visible gaps between cells are desired.
- Use `border-collapse: collapse` for traditional table layouts.

---

## Notes

- The `padding` property controls space inside cells.
- The `border-spacing` property controls space between cells.
- `border-spacing` only works with `border-collapse: separate`.
- Proper spacing improves readability and usability.

---

## Related Articles

- [[HTML Tables]]
- [[CSS Table Borders]]
- [[CSS Borders]]
- [[CSS Border Collapse]]
- [[CSS Width]]
- [[CSS Height]]