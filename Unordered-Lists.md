# HTML Unordered Lists

The `<ul>` element creates an unordered list.

Unordered lists display items using bullet points rather than numbers and are commonly used when the order of the items is not important.

---

## Basic Syntax

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### Output

```text
• HTML
• CSS
• JavaScript
```

---

## The `<li>` Element

The `<li>` element defines a list item.

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

Each list item is placed within its own `<li>` element.

---

## Why Use an Unordered List?

Unordered lists are useful when the order of items does not matter.

Examples include:

- Shopping lists
- Navigation menus
- Feature lists
- Categories
- Ingredients

---

## List Items

Each item appears on its own line with a bullet point.

```html
<ul>
    <li>Apples</li>
    <li>Bananas</li>
    <li>Oranges</li>
</ul>
```

### Output

```text
• Apples
• Bananas
• Oranges
```

---

## Nested Unordered Lists

Lists can be nested inside other lists.

```html
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>

    <li>Backend
        <ul>
            <li>Python</li>
            <li>PHP</li>
        </ul>
    </li>
</ul>
```

### Output

```text
• Frontend
    • HTML
    • CSS
    • JavaScript

• Backend
    • Python
    • PHP
```

Nested lists help organize related information.

---

## Navigation Menu Example

Unordered lists are commonly used to build navigation menus.

```html
<ul>
    <li>Home</li>
    <li>About</li>
    <li>Products</li>
    <li>Contact</li>
</ul>
```

Many website navigation systems use unordered lists combined with CSS styling.

---

## Bullet Styles

Browsers provide several bullet styles.

### Disc (Default)

```html
<ul style="list-style-type: disc;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

Output:

```text
• HTML
• CSS
```

---

### Circle

```html
<ul style="list-style-type: circle;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

Output:

```text
○ HTML
○ CSS
```

---

### Square

```html
<ul style="list-style-type: square;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

Output:

```text
■ HTML
■ CSS
```

---

### No Bullets

```html
<ul style="list-style-type: none;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

The list displays without bullets.

---

## Common Uses

Unordered lists are commonly used for:

- Navigation menus
- Shopping lists
- Feature lists
- Categories
- Ingredients
- General collections of related items

---

## Best Practices

- Use unordered lists when item order is unimportant.
- Keep list items concise and easy to read.
- Use nested lists only when necessary.
- Keep related content grouped together.
- Use CSS to customize list appearance when needed.

---

## Notes

- The `<ul>` element creates an unordered list.
- The `<li>` element represents a list item.
- Unordered lists display bullet points by default.
- Lists can be nested inside other lists.
- CSS can be used to customize bullet styles.

---

## Related Articles

- [[HTML Ordered Lists]]
- [[HTML Description Lists]]
- [[HTML Tags & Elements]]
- [[HTML Block-Level vs Inline Elements]]