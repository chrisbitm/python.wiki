# HTML Block-Level vs Inline Elements

HTML elements are generally categorized as either block-level elements or inline elements.

Understanding the difference helps explain how elements are displayed and how they can be nested within one another.

---

## Block-Level Elements

Block-level elements typically begin on a new line and occupy the full available width of their container.

### Example

```html
<h1>Heading</h1>
<p>Paragraph</p>
<div>Container</div>
```

### Common Block-Level Elements

| Element | Purpose |
|----------|----------|
| `<h1>` - `<h6>` | Headings |
| `<p>` | Paragraphs |
| `<div>` | Generic container |
| `<section>` | Section of content |
| `<article>` | Independent content |
| `<header>` | Introductory content |
| `<footer>` | Footer content |
| `<hr>` | Thematic break |

---

## Inline Elements

Inline elements remain within the flow of surrounding text and do not begin on a new line.

### Example

```html
<p>
    This contains
    <strong>inline content</strong>
    within a paragraph.
</p>
```

### Common Inline Elements

| Element | Purpose |
|----------|----------|
| `<a>` | Hyperlink |
| `<b>` | Bold text |
| `<strong>` | Important text |
| `<i>` | Italic text |
| `<em>` | Emphasized text |
| `<mark>` | Highlighted text |
| `<span>` | Generic inline container |
| `<br>` | Line break |

---

## Nesting Elements

HTML elements can be placed inside other elements. This is known as nesting.

```html
<div>
    <p>Hello World</p>
</div>
```

In this example:

- `<div>` is the parent element.
- `<p>` is the child element.
- The `<p>` element is nested inside the `<div>` element.

---

## Nesting Rules

Inline elements can generally be placed inside block-level elements.

```html
<p>
    This paragraph contains a
    <strong>strong</strong>
    element.
</p>
```

Elements should be nested according to their intended purpose.

Incorrect:

```html
<p>
    Text
    <hr>
</p>
```

Most browsers will automatically correct invalid nesting, but properly structured HTML is recommended.

---

## Best Practices

- Use elements according to their intended purpose.
- Use block-level elements to organize page structure.
- Use inline elements for text-level content.
- Maintain proper nesting of elements.
- Do not use elements solely for their visual appearance.

---

## Notes

- Block-level elements typically begin on a new line.
- Inline elements typically remain within surrounding text.
- Browser behavior may vary when invalid nesting occurs.
- CSS can change how elements are displayed while preserving their meaning.

---

## Related Articles

- [[Tags & Elements]]
- [[Parent and Child Elements]]
- [[Paragraphs and Preformatted Text]]
- [[Semantic Elements]]
- [[HTML Empty Elements (Void Elements)]]