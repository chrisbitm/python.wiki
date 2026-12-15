# Span Element

The `<span>` element is a generic inline container used to group text or other inline content.

Unlike semantic elements, the `<span>` element does not provide any special meaning. It is commonly used to apply styles or identify portions of content.

---

## Basic Syntax

```html
<span>
    Inline content
</span>
```

The `<span>` element does not create a new line and remains within the surrounding content.

---

## Basic Example

```html
<p>
    This sentence contains a
    <span>span element</span>.
</p>
```

The span becomes part of the surrounding text.

---

## Applying Styles

The `<span>` element is commonly used for styling specific text.

```html
<p>
    This is
    <span style="color: red;">
        important
    </span>
    text.
</p>
```

In this example, only the text within the `<span>` element is affected.

---

## Using Classes

A class can be assigned to a span element.

```html
<span class="warning">
    Important Message
</span>
```

Classes are commonly used with CSS and JavaScript.

---

## Using IDs

A span can also have a unique identifier.

```html
<span id="status">
    Online
</span>
```

IDs can be used for styling, scripting, or internal page navigation.

---

## Common Uses

The `<span>` element is commonly used for:

- Styling specific words or phrases
- Highlighting content
- Applying CSS classes
- JavaScript interactions
- Grouping inline content

---

## Best Practices

- Use semantic elements when appropriate.
- Use `<span>` when no suitable semantic element exists.
- Avoid excessive nesting.
- Use meaningful class and id names.
- Keep markup simple and easy to understand.

---

## Notes

- The `<span>` element is an inline element.
- The `<span>` element has no semantic meaning by itself.
- It is commonly used with CSS and JavaScript.
- Unlike `<div>`, the `<span>` element does not begin on a new line.

---

## Related Articles

- [[HTML DIV Elements]]
- [[HTML Block-Level vs Inline Elements]]
- [[HTML Element Hierarchy]]
- [[HTML Attributes]]
- [[HTML Inline Styles]]