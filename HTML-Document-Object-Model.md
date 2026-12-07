# HTML Document Object Model (DOM)

The Document Object Model (DOM) is a programming interface that represents an HTML document as a structured tree of objects.

When a web browser loads an HTML document, it creates a DOM that allows scripts, such as JavaScript, to access and modify the page.

---

## How the DOM Works

The browser reads the HTML document and converts it into a hierarchical structure known as a tree.

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome</h1>
    <p>Hello World</p>
</body>
</html>
```

The browser interprets the document as:

```text
Document
└── html
    ├── head
    │   └── title
    │       └── "My Website"
    │
    └── body
        ├── h1
        │   └── "Welcome"
        │
        └── p
            └── "Hello World"
```

This structure is known as the **DOM Tree**.

---

## Parent and Child Elements

Elements within the DOM can have parent and child relationships.

Example:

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

## Sibling Elements

Elements that share the same parent are known as sibling elements.

Example:

```html
<body>
    <h1>Heading</h1>
    <p>Paragraph One</p>
    <p>Paragraph Two</p>
</body>
```

DOM Structure:

```text
body
├── h1
├── p
└── p
```

The two `<p>` elements are siblings because they share the same parent element.

---

## Why the DOM Is Important

The DOM allows web browsers and scripts to:

- Access page elements.
- Modify content.
- Change styles.
- Add new elements.
- Remove existing elements.
- Respond to user interaction.

For example, JavaScript can change the content of a page:

```javascript
document.querySelector("h1").textContent = "New Heading";
```

The browser updates the DOM, which then updates what is displayed on the page.

---

## Inspecting the DOM

Modern browsers provide Developer Tools that allow you to inspect the DOM.

To open Developer Tools:

```text
F12
```

or

```text
Ctrl + Shift + I
```

You can then use the **Elements** panel to view the DOM tree and inspect HTML elements.

---

## DOM vs HTML Source

The HTML source code and the DOM are related, but they are not the same thing.

HTML Source:

```html
<p>Hello World</p>
```

DOM Representation:

```text
p
└── "Hello World"
```

The HTML document defines the structure, while the DOM is the browser's object-based representation of that structure.

---

## Best Practices

- Use proper HTML structure to create a clear DOM hierarchy.
- Keep elements properly nested.
- Use meaningful elements whenever possible.
- Avoid unnecessarily complex nesting.

---

## Notes

- Every HTML document is converted into a DOM by the browser.
- The DOM is organized as a tree of objects.
- Elements can have parent, child, and sibling relationships.
- JavaScript commonly interacts with the DOM to create dynamic web pages.
- Developer Tools allow you to inspect and explore the DOM.

---

## Related Articles

- [[HTML Tags & Elements]]
- [[HTML Parent and Child Elements]]
- [[HTML Block-Level vs Inline Elements]]
- [[HTML Simple Document]]
- [[HTML Page Inspection]]