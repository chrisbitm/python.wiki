# CSS :nth-child()

The `:nth-child()` pseudo-class selects elements based on their position within a parent element.

It is commonly used to style alternating rows in tables, highlight specific items, and create repeating visual patterns.

---

## Basic Syntax

```css
selector:nth-child(value) {
    property: value;
}
```

Example:

```css
tr:nth-child(2) {
    background-color: yellow;
}
```

This selects the second table row.

---

## Select a Specific Element

The following example selects the third paragraph.

```css
p:nth-child(3) {
    color: red;
}
```

Only the third child element is affected.

---

## Even Elements

The `even` keyword selects every even-numbered element.

```css
tr:nth-child(even) {
    background-color: #D6EEEE;
}
```

Rows selected:

```text
2
4
6
8
10
...
```

This technique is commonly used for alternating row colors in tables.

---

## Odd Elements

The `odd` keyword selects every odd-numbered element.

```css
tr:nth-child(odd) {
    background-color: #F2F2F2;
}
```

Rows selected:

```text
1
3
5
7
9
...
```

---

## Zebra Striping Tables

Alternating row colors help improve readability.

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

    <tr>
        <td>Jacob</td>
        <td>22</td>
    </tr>
</table>
```

### CSS

```css
tr:nth-child(even) {
    background-color: #D6EEEE;
}
```

Every even-numbered row receives a light blue background.

---

## Every Third Element

A number followed by `n` selects elements on a repeating pattern.

```css
tr:nth-child(3n) {
    background-color: yellow;
}
```

Rows selected:

```text
3
6
9
12
...
```

---

## Every Fourth Element

```css
li:nth-child(4n) {
    color: red;
}
```

Elements selected:

```text
4
8
12
16
...
```

---

## Starting at a Specific Element

You can select every third element beginning with the second item.

```css
li:nth-child(3n + 2) {
    color: blue;
}
```

Elements selected:

```text
2
5
8
11
14
...
```

---

## First Few Elements

The following example selects the first three elements.

```css
li:nth-child(-n + 3) {
    font-weight: bold;
}
```

Elements selected:

```text
1
2
3
```

---

## Highlighting a Specific Row

```css
tr:nth-child(5) {
    background-color: orange;
}
```

Only the fifth row is selected.

---

## Lists Example

### HTML

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Python</li>
    <li>Java</li>
</ul>
```

### CSS

```css
li:nth-child(odd) {
    background-color: #F2F2F2;
}
```

Alternate list items receive a background color.

---

## Common Uses

The `:nth-child()` pseudo-class is commonly used for:

- Zebra-striped tables
- Alternating list styles
- Grid layouts
- Repeating visual patterns
- Highlighting specific rows or columns
- Improving readability

---

## Best Practices

- Use alternating row colors sparingly.
- Choose colors with sufficient contrast.
- Test styles on different screen sizes.
- Use `even` and `odd` for simple repeating patterns.
- Use numeric formulas only when necessary.

---

## Notes

- `:nth-child()` is a CSS pseudo-class.
- Elements are numbered starting at 1, not 0.
- The pseudo-class selects elements based on their position within a parent.
- Common values include `even`, `odd`, numbers, and formulas using `n`.

---

## Related Articles

- [[CSS Selectors]]
- [[CSS Anchor States]]
- [[CSS Table Borders]]
- [[CSS Background Colors]]
- [[HTML Tables]]