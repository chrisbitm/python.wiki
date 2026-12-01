# HTML Paragraphs and Preformatted Text

HTML provides several elements for displaying text content. The most common are the paragraph (`<p>`) element and the preformatted text (`<pre>`) element.

---

## Paragraphs

The `<p>` element defines a paragraph of text.

Each paragraph begins on a new line, and browsers typically add space between paragraphs.

```html
<p>This is a paragraph of text.</p>

<p>This is another paragraph of text.</p>
```

### Output

```text
This is a paragraph of text.

This is another paragraph of text.
```

---

## Whitespace Handling

Browsers automatically collapse consecutive spaces, tabs, and line breaks into a single space.

The following examples render the same result:

```html
<p>
This paragraph
contains multiple lines
of text.
</p>
```

```html
<p>
This paragraph     contains multiple lines     of text.
</p>
```

### Output

```text
This paragraph contains multiple lines of text.
```

Because of this behavior, HTML should not be used to control spacing or layout through extra spaces and line breaks.

---

## Preformatted Text

The `<pre>` element preserves whitespace exactly as it appears in the source code.

This is useful for displaying:

- Poems
- ASCII art
- Code examples
- Text where spacing is important

```html
<pre>
Roses are red.
    Violets are blue.
        HTML is fun.
</pre>
```

### Output

```text
Roses are red.
    Violets are blue.
        HTML is fun.
```

Unlike the `<p>` element, the `<pre>` element preserves indentation, spaces, and line breaks.

---

## Best Practices

- Use `<p>` for normal text content.
- Use `<pre>` when spacing and formatting must be preserved.
- Do not add extra spaces or line breaks to control page layout.
- Use CSS for presentation and styling.

---

## Notes

- Browsers automatically collapse multiple spaces within normal text.
- Paragraphs create separate blocks of content.
- Preformatted text preserves whitespace exactly as written.

---

## Related Articles

- [[Tags & Elements]]
- [[Simple HTML Document]]
- [[Headings]]
- [[Formatting]]