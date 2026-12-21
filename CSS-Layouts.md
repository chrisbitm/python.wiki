# CSS Layout

CSS layout techniques determine how HTML elements are positioned and displayed on a page.

While HTML defines the structure of a page, CSS controls the arrangement of that structure.

Modern layouts are commonly created using:

- Float
- Flexbox
- Grid

---

## Float Layouts

The `float` property was one of the earliest techniques used for page layouts.

### HTML

```html
<div class="sidebar">
    Sidebar
</div>

<div class="content">
    Main Content
</div>
```

### CSS

```css
.sidebar {
    float: left;
    width: 25%;
}

.content {
    float: left;
    width: 75%;
}
```

### Layout

```text
┌─────────┬─────────────────┐
│ Sidebar │ Main Content    │
└─────────┴─────────────────┘
```

### Advantages

- Widely supported.
- Useful for simple layouts.

### Disadvantages

- Can be difficult to maintain.
- Requires clearfix techniques.
- Largely replaced by Flexbox and Grid.

---

## Flexbox Layouts

Flexbox is designed for one-dimensional layouts.

### HTML

```html
<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

### CSS

```css
.container {
    display: flex;
}
```

### Layout

```text
┌────────┬────────┬────────┐
│ Item 1 │ Item 2 │ Item 3 │
└────────┴────────┴────────┘
```

---

## Flex Direction

Items can also be displayed vertically.

```css
.container {
    display: flex;
    flex-direction: column;
}
```

### Layout

```text
┌────────┐
│ Item 1 │
├────────┤
│ Item 2 │
├────────┤
│ Item 3 │
└────────┘
```

---

## Grid Layouts

CSS Grid is designed for two-dimensional layouts.

### HTML

```html
<div class="container">
    <div>Box 1</div>
    <div>Box 2</div>
    <div>Box 3</div>
    <div>Box 4</div>
</div>
```

### CSS

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
}
```

### Layout

```text
┌────────┬────────┐
│ Box 1  │ Box 2  │
├────────┼────────┤
│ Box 3  │ Box 4  │
└────────┴────────┘
```

---

## Float vs Flexbox vs Grid

| Feature | Float | Flexbox | Grid |
|----------|----------|----------|----------|
| One-dimensional layouts | Limited | Excellent | Excellent |
| Two-dimensional layouts | Poor | Limited | Excellent |
| Modern usage | Rare | Common | Common |
| Ease of use | Moderate | Easy | Easy |
| Responsive layouts | Difficult | Good | Excellent |

---

## Which Layout Technique Should You Use?

### Float

Use for:

- Text wrapping
- Legacy layouts

### Flexbox

Use for:

- Navigation bars
- Menus
- Toolbars
- Horizontal or vertical alignment

### Grid

Use for:

- Page layouts
- Dashboards
- Galleries
- Complex interfaces

---

## Responsive Layouts

Modern websites often use responsive layouts.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 250px 1fr;
}
```

```text
┌────────────┬─────────────────┐
│ Sidebar    │ Main Content    │
└────────────┴─────────────────┘
```

The layout adjusts to different screen sizes.

---

## Best Practices

- Use Flexbox for one-dimensional layouts.
- Use Grid for two-dimensional layouts.
- Avoid using floats for full page layouts when modern alternatives are available.
- Design layouts that adapt to different screen sizes.
- Keep layouts simple and maintainable.

---

## Notes

- CSS controls the positioning of content.
- Flexbox and Grid are the modern layout standards.
- Float-based layouts are primarily maintained for legacy support.
- Layout techniques can be combined on the same page.

---

## Related Articles

- [[HTML Layout]]
- [[HTML Semantic Elements]]
- [[HTML DIV Elements]]
- [[CSS Width]]
- [[CSS Height]]