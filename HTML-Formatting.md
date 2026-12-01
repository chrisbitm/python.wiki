# HTML Formatting

HTML provides several elements that can change the appearance and meaning of text. Some formatting elements are purely visual, while others add semantic meaning that can be used by browsers, screen readers, and search engines.

---

## Bold Text

### `<b>`

The `<b>` element displays text in bold without adding special semantic meaning.

```html
<p><b>This text is bold.</b></p>
```

### `<strong>`

The `<strong>` element indicates that text is important. Browsers typically display it in bold.

```html
<p><strong>Warning:</strong> This action cannot be undone.</p>
```

### When to Use

- Use `<b>` for visual emphasis.
- Use `<strong>` when the text has importance or urgency.

---

## Italic Text

### `<i>`

The `<i>` element displays text in italics without adding emphasis.

```html
<p>This text is <i>italic</i>.</p>
```

### `<em>`

The `<em>` element emphasizes text. Browsers typically display it in italics.

```html
<p>Please <em>do not</em> touch the display.</p>
```

### When to Use

- Use `<i>` for alternate voice, foreign words, or technical terms.
- Use `<em>` when text should be emphasized.

---

## Highlighted Text

### `<mark>`

The `<mark>` element highlights text to indicate relevance or importance within a particular context.

```html
<p>You searched for the word: <mark>Tomato</mark>.</p>
```

---

## Deleted and Inserted Text

### `<del>`

The `<del>` element represents content that has been removed from a document.

```html
<p>This policy is <del>terminated</del>.</p>
```

### `<ins>`

The `<ins>` element represents content that has been added to a document.

```html
<p>This policy is <ins>updated</ins>.</p>
```

### Example

```html
<p>
    This policy is
    <del>terminated</del>
    <ins>updated</ins>.
</p>
```

---

## Strikethrough Text

### `<s>`

The `<s>` element indicates content that is no longer accurate or relevant.

```html
<p>Sale: <s>$3.99</s> $2.34</p>
```

---

## Subscript and Superscript

### `<sub>`

The `<sub>` element displays text slightly below the normal text line.

```html
<p>H<sub>2</sub>O</p>
```

Common uses include:

- Chemical formulas
- Mathematical notation

---

### `<sup>`

The `<sup>` element displays text slightly above the normal text line.

```html
<p>2<sup>3</sup> equals 8</p>
```

Common uses include:

- Exponents
- Footnotes
- Citations

---

## Best Practices

- Use semantic elements whenever possible.
- Use `<strong>` instead of `<b>` when text conveys importance.
- Use `<em>` instead of `<i>` when text requires emphasis.
- Use formatting elements to enhance content, not replace proper structure.

---

## Notes

- Most formatting elements affect both presentation and meaning.
- Browsers may apply default styling differently.
- CSS can be used to customize the appearance of formatted text.

---

## Related Articles

- [[Paragraphs and Preformatted Text]]
- [[Headings]]
- [[Tags & Elements]]
- [[Inline Styles]]