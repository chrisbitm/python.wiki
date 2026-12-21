# HTML Description Lists

The `<dl>` element creates a description list.

Description lists are used to display terms and their corresponding descriptions, definitions, or explanations.

Unlike ordered and unordered lists, description lists consist of terms and descriptions rather than list items.

---

## Basic Syntax

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>

    <dt>JavaScript</dt>
    <dd>A programming language used for web development.</dd>
</dl>
```

---

## Description List Elements

A description list uses three elements:

| Element | Purpose |
|----------|----------|
| `<dl>` | Defines a description list. |
| `<dt>` | Defines a term. |
| `<dd>` | Defines a description for a term. |

---

## Basic Example

```html
<dl>
    <dt>HTML</dt>
    <dd>Defines the structure of web pages.</dd>

    <dt>CSS</dt>
    <dd>Controls the appearance and layout of web pages.</dd>

    <dt>JavaScript</dt>
    <dd>Adds interactivity to web pages.</dd>
</dl>
```

### Output

```text
HTML
    Defines the structure of web pages.

CSS
    Controls the appearance and layout of web pages.

JavaScript
    Adds interactivity to web pages.
```

---

## Multiple Descriptions

A term may have multiple descriptions.

```html
<dl>
    <dt>HTML</dt>

    <dd>HyperText Markup Language</dd>
    <dd>The standard markup language for web pages.</dd>
</dl>
```

---

## Multiple Terms

Multiple terms may share the same description.

```html
<dl>
    <dt>Color</dt>
    <dt>Colour</dt>

    <dd>
        Refers to the visual appearance of an object.
    </dd>
</dl>
```

---

## Common Uses

Description lists are commonly used for:

- Glossaries
- Dictionaries
- Frequently Asked Questions (FAQs)
- Technical documentation
- Product specifications
- Metadata displays

---

## FAQ Example

```html
<dl>
    <dt>What is HTML?</dt>

    <dd>
        HTML is used to structure web content.
    </dd>

    <dt>What is CSS?</dt>

    <dd>
        CSS is used to style web content.
    </dd>
</dl>
```

This format works well when questions and answers are paired together.

---

## Product Specification Example

```html
<dl>
    <dt>Processor</dt>
    <dd>Intel Core i7</dd>

    <dt>Memory</dt>
    <dd>16 GB</dd>

    <dt>Storage</dt>
    <dd>512 GB SSD</dd>
</dl>
```

Description lists are useful for displaying key-value information.

---

## Nested Content

Descriptions can contain other HTML elements.

```html
<dl>
    <dt>Programming Languages</dt>

    <dd>
        <ul>
            <li>Python</li>
            <li>JavaScript</li>
            <li>Java</li>
        </ul>
    </dd>
</dl>
```

Complex content can be included inside a description.

---

## Description Lists vs Other Lists

### Ordered List

```html
<ol>
    <li>Step One</li>
    <li>Step Two</li>
</ol>
```

Used when order matters.

---

### Unordered List

```html
<ul>
    <li>Apple</li>
    <li>Orange</li>
</ul>
```

Used when order does not matter.

---

### Description List

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
</dl>
```

Used when displaying terms and descriptions.

---

## Best Practices

- Use description lists for terms and definitions.
- Keep descriptions concise and easy to read.
- Use clear and meaningful terms.
- Consider description lists for FAQs and reference material.
- Avoid using description lists when ordered or unordered lists are more appropriate.

---

## Notes

- The `<dl>` element defines a description list.
- The `<dt>` element defines a term.
- The `<dd>` element defines a description.
- Multiple terms can share a description.
- Multiple descriptions can be associated with a single term.

---

## Related Articles

- [[HTML Ordered Lists]]
- [[HTML Unordered Lists]]
- [[HTML Tags & Elements]]
- [[HTML Block-Level vs Inline Elements]]