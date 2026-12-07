# HTML DIV Elements

The `<div>` element is a generic container used to group and organize HTML content.

Unlike semantic elements such as `<header>`, `<main>`, or `<article>`, the `<div>` element does not convey any specific meaning. It is commonly used for grouping content and applying styles.

---

## Basic Syntax

```html
<div>
    Content goes here.
</div>
```

The `<div>` element acts as a container for other HTML elements.

---

## Grouping Content

The `<div>` element can be used to group related content together.

```html
<div>
    <h2>About Me</h2>

    <p>
        This section contains information about me.
    </p>
</div>
```

In this example, the heading and paragraph belong to the same content group.

---

## Multiple Elements

A `<div>` element can contain multiple child elements.

```html
<div>
    <h2>Products</h2>

    <p>Product information.</p>

    <a href="products.html">
        View Products
    </a>
</div>
```

The `<div>` acts as the parent element for all enclosed content.

---

## Nesting DIV Elements

`<div>` elements can be nested inside one another.

```html
<div>
    <h1>Website Title</h1>

    <div>
        <h2>News</h2>

        <p>Latest updates...</p>
    </div>
</div>
```

### Hierarchy

```text
div
├── h1
└── div
    ├── h2
    └── p
```

Nested `<div>` elements help organize complex page layouts.

---

## Using Classes

Classes are commonly assigned to `<div>` elements to identify groups of content.

```html
<div class="container">
    <h1>Welcome</h1>
</div>
```

The class can then be targeted by CSS or JavaScript.

---

## Using IDs

A unique identifier can be assigned using the `id` attribute.

```html
<div id="main-content">
    Main content goes here.
</div>
```

IDs are often used for:

- Navigation
- Styling
- JavaScript interaction
- Internal page links

---

## Page Layout Example

The `<div>` element is frequently used to divide a page into sections.

```html
<div id="header">
    Header Content
</div>

<div id="navigation">
    Navigation Content
</div>

<div id="content">
    Main Content
</div>

<div id="footer">
    Footer Content
</div>
```

This approach was widely used before semantic elements became common.

---

## DIV vs Semantic Elements

A `<div>` element provides no inherent meaning.

```html
<div>
    Navigation Links
</div>
```

Semantic elements provide additional context.

```html
<nav>
    Navigation Links
</nav>
```

Because semantic elements describe their purpose, they are often preferred when an appropriate element exists.

---

## Common Uses

The `<div>` element is commonly used for:

- Grouping related content
- Creating layouts
- Applying CSS styles
- Organizing page sections
- JavaScript interactions

---

## Best Practices

- Use semantic elements when they accurately describe the content.
- Use `<div>` when no suitable semantic element exists.
- Give meaningful class and id names.
- Avoid excessive nesting whenever possible.
- Keep document structure simple and organized.

---

## Notes

- The `<div>` element is a block-level element.
- The `<div>` element has no semantic meaning by itself.
- A `<div>` element can contain most other HTML elements.
- Multiple `<div>` elements are commonly used to organize page content.

---

## Related Articles

- [[HTML Element Hierarchy]]
- [[HTML Block-Level vs Inline Elements]]
- [[HTML Semantic Elements]]
- [[HTML Attributes]]
- [[HTML Internal Styles]]
- [[HTML External Stylesheets]]