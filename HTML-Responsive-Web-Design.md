# HTML Responsive Web Design

Responsive Web Design (RWD) is an approach to web development that allows web pages to adapt to different screen sizes and devices.

A responsive website should remain usable and readable on:

- Desktop computers
- Laptops
- Tablets
- Smartphones

---

## Why Responsive Design Matters

People access websites using many different devices and screen sizes.

A page that looks good on a desktop monitor may be difficult to use on a mobile phone if it is not responsive.

Responsive design helps ensure a consistent user experience across devices.

---

## Responsive Layouts

Responsive layouts adjust based on the available screen space.

Example:

```text
Desktop
┌─────────┬─────────────────┐
│ Sidebar │ Main Content    │
└─────────┴─────────────────┘
```

```text
Mobile
┌─────────────────┐
│ Sidebar         │
├─────────────────┤
│ Main Content    │
└─────────────────┘
```

The layout changes to fit the device.

---

## The Viewport Meta Tag

Responsive websites typically include a viewport meta tag.

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

### What It Does

| Setting | Purpose |
|----------|----------|
| `width=device-width` | Matches the page width to the device width. |
| `initial-scale=1.0` | Sets the initial zoom level. |

Without this tag, mobile devices may display pages incorrectly.

---

## Flexible Widths

Responsive designs often use percentage-based widths instead of fixed pixel values.

### Fixed Width

```css
div {
    width: 800px;
}
```

The element remains 800 pixels wide.

---

### Flexible Width

```css
div {
    width: 100%;
}
```

The element grows and shrinks with its container.

---

## Responsive Images

Images should adapt to the available space.

```css
img {
    max-width: 100%;
    height: auto;
}
```

### Benefits

- Prevents images from overflowing containers.
- Maintains the image's aspect ratio.
- Improves usability on smaller screens.

---

## The Picture Element

The `<picture>` element can provide different images for different devices.

```html
<picture>
    <source media="(min-width: 800px)"
            srcset="desktop.jpg">

    <img src="mobile.jpg"
         alt="Responsive Image">
</picture>
```

The browser selects the most appropriate image.

---

## Responsive Tables

Large tables may be difficult to view on smaller screens.

Example:

```css
table {
    width: 100%;
}
```

Using percentage-based widths allows tables to adapt to available space.

---

## Flexbox

Flexbox is commonly used for responsive layouts.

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

Flexbox makes it easier to arrange content on different screen sizes.

---

## Grid Layouts

CSS Grid is commonly used for modern responsive websites.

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

Grid provides greater control over complex layouts.

---

## Media Queries

Media queries allow styles to change depending on screen size.

### Example

```css
@media (max-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```

The styles are applied only when the screen width is 600 pixels or less.

---

## Common Responsive Design Techniques

Responsive websites commonly use:

- Flexible layouts
- Percentage-based widths
- Responsive images
- Viewport metadata
- Flexbox
- Grid
- Media queries

---

## Best Practices

- Include the viewport meta tag.
- Design for multiple screen sizes.
- Use flexible widths where appropriate.
- Use responsive images.
- Test layouts on different devices.
- Keep content readable without zooming.

---

## Notes

- Responsive design adapts to different devices and screen sizes.
- The viewport meta tag is essential for mobile-friendly pages.
- Flexbox and Grid are common layout techniques.
- CSS media queries allow layouts to change based on screen size.
- Modern websites are expected to be responsive.

---

## Related Articles

- [[HTML Metadata]]
- [[HTML Picture Element]]
- [[HTML Images]]
- [[CSS Layout]]
- [[CSS Width]]
- [[CSS Grid]]
- [[CSS Flexbox]]