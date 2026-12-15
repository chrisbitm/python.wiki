# Table Sizes

CSS table sizing properties control the width and height of tables, rows, columns, and cells.

Proper sizing can improve readability, organization, and overall presentation.

---

## Table Width

The `width` property controls the horizontal size of a table.

### Fixed Width

```css
table {
    width: 800px;
}
```

The table will remain 800 pixels wide regardless of the screen size.

---

### Percentage Width

```css
table {
    width: 100%;
}
```

The table expands to fill its available container.

Percentage widths are commonly used for responsive layouts.  Responsive Layouts automatically adjusts to different screen sizes and devices

Using percentage-based widths allows tables to expand and shrink with their container.

This approach is commonly used in modern web design to improve usability on phones, tablets, laptops, and desktop computers.

---

## Table Height

The `height` property controls the vertical size of a table.

```css
table {
    height: 300px;
}
```

The browser attempts to display the table at the specified height.

---

## Cell Width

Table cells can be assigned a width.

```css
td {
    width: 200px;
}
```

The browser uses this width when calculating the table layout.

### Individual Cell

```html
<td style="width: 200px;">
    John
</td>
```

This applies the width to a single cell.

Using CSS selectors is generally preferred because styles are easier to maintain and reuse.

---

## Cell Height

Table cells can also have a specified height.

```css
td {
    height: 50px;
}
```

This increases the height of the table cells.

---

## Header Width

Column widths are often applied to header cells.

```css
th {
    width: 25%;
}
```

This can help create evenly sized columns.

---

## Minimum Width

The `min-width` property sets the smallest width an element can have.

```css
table {
    min-width: 500px;
}
```

The table will not become narrower than 500 pixels.

---

## Maximum Width

The `max-width` property limits how wide an element can become.

```css
table {
    max-width: 1200px;
}
```

The table can grow up to 1200 pixels wide, but no larger.

---

## Minimum Height

The `min-height` property specifies a minimum height.

```css
table {
    min-height: 200px;
}
```

---

## Maximum Height

The `max-height` property specifies a maximum height.

```css
table {
    max-height: 600px;
}
```

---

## Responsive Tables

Percentage-based widths help tables adapt to different screen sizes.

```css
table {
    width: 100%;
}
```

This is one of the most common approaches for modern websites.

---

## Fixed Layout

The `table-layout` property controls how column widths are calculated.

### Automatic Layout

```css
table {
    table-layout: auto;
}
```

The browser adjusts column widths based on content.

---

### Fixed Layout

```css
table {
    table-layout: fixed;
    width: 100%;
}
```

Column widths are determined by the table width and any assigned widths.

This can improve performance on large tables.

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
    width: 100%;
    min-width: 500px;
    table-layout: auto;
}

th {
    width: 50%;
}

th,
td {
    padding: 10px;
}
```

---

## Common Uses

Table sizing is commonly used for:

- Reports
- Dashboards
- Financial data
- Product catalogs
- Inventory lists
- Statistical information

---

## Best Practices

- Use percentage widths for responsive layouts.
- Use `min-width` to prevent tables from becoming too narrow.
- Keep column widths consistent when possible.
- Avoid excessively large fixed widths.
- Use CSS selectors instead of inline styles when practical.

---

## Notes

- The `width` property controls horizontal size.
- The `height` property controls vertical size.
- CSS sizing properties can be applied to tables, rows, headers, and cells.
- The `table-layout` property affects how column widths are calculated.
- Modern websites commonly use `width: 100%` for responsive tables.

---

## Related Articles

- [[HTML Tables]]
- [[CSS Table Borders]]
- [[CSS Padding]]
- [[CSS Width]]
