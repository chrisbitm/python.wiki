# HTML Abbreviations

The `<abbr>` element represents an abbreviation or acronym.

It helps provide additional information about shortened words and can improve accessibility by allowing the full term to be supplied.

---

## Basic Syntax

```html
<abbr title="HyperText Markup Language">
    HTML
</abbr>
```

### Output

HTML

When a user hovers over the abbreviation, the browser may display the value of the `title` attribute as a tooltip.

---

## The title Attribute

The `title` attribute is commonly used with the `<abbr>` element to specify the full meaning of the abbreviation.

```html
<p>
    The <abbr title="World Wide Web">WWW</abbr>
    is a system of interconnected documents.
</p>
```

### Example

| Abbreviation | Full Meaning |
|-------------|-------------|
| HTML | HyperText Markup Language |
| CSS | Cascading Style Sheets |
| JS | JavaScript |
| WWW | World Wide Web |
| API | Application Programming Interface |

---

## Acronyms and Initialisms

The `<abbr>` element can be used for both abbreviations and acronyms.

```html
<p>
    <abbr title="Application Programming Interface">
        API
    </abbr>
</p>
```

```html
<p>
    <abbr title="World Health Organization">
        WHO
    </abbr>
</p>
```

---

## Accessibility Benefits

Providing a full description helps assistive technologies understand abbreviated terms.

```html
<p>
    Learn <abbr title="HyperText Markup Language">HTML</abbr>
    to build web pages.
</p>
```

Screen readers may use the expanded text to provide additional context to users.

---

## Multiple Abbreviations

A document may contain multiple abbreviations.

```html
<p>
    <abbr title="HyperText Markup Language">HTML</abbr>
    and
    <abbr title="Cascading Style Sheets">CSS</abbr>
    are commonly used together.
</p>
```

---

## Best Practices

- Include the `title` attribute whenever possible.
- Use clear and descriptive expansions.
- Spell out uncommon abbreviations on their first occurrence.
- Use abbreviations consistently throughout the document.
- Avoid abbreviating terms that may confuse readers.

---

## Notes

- The `<abbr>` element is an inline element.
- The `title` attribute is commonly used to define the full meaning of an abbreviation.
- Browsers often display the expanded text as a tooltip.
- The `<abbr>` element can represent both abbreviations and acronyms.

---

## Related Articles

- [[HTML Formatting]]
- [[HTML Quotations and Citations]]
- [[HTML Attributes]]
- [[HTML Block-Level vs Inline Elements]]