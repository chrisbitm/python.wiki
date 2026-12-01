# HTML Inline Styles

Inline styles allow CSS rules to be applied directly to an HTML element using the `style` attribute.

Unlike external stylesheets or internal style blocks, inline styles affect only the element in which they are defined.

---

## Syntax

Inline styles are written inside the `style` attribute.

```html
<tag style="property:value;">
```

Multiple CSS declarations can be separated with semicolons.

```html
<tag style="property:value; property:value;">
```

---

## Examples

### Changing Text Color

```html
<h1 style="color: blue;">Notice</h1>
```

### Multiple Declarations

```html
<p style="color: red; font-size: 20px;">
    Warning!
</p>
```

---

## Advantages

- Simple to apply.
- Useful for testing styles.
- Affects only the selected element.

---

## Disadvantages

- Can become difficult to maintain.
- Reusing styles requires repeating code.
- Mixing content and presentation can reduce readability.

---

## Best Practices

- Use inline styles sparingly.
- Keep styles simple and easy to read.
- Consider other styling methods when multiple elements require the same styles.

---

## Notes

- Inline styles use the `style` attribute.
- Each declaration consists of a property and a value.
- Multiple declarations are separated by semicolons.

---

## Related Articles

- [[Attributes]]
- [[Formatting]]
