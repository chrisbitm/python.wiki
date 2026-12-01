# HTML Page Inspection

## Opening Developer Tools

Most desktop browsers support one of the following keyboard shortcuts:

```text
F12
```

or

```text
Ctrl + Shift + I
```

Safari on macOS typically uses:

```text
Option + Command + I
```

You can also:

1. Right-click anywhere on a web page.
2. Select **Inspect** or **Inspect Element**.
---

## Inspecting Elements

The **Elements** panel displays the HTML structure of the current page.

Example:

```html
<body>
    <h1>Welcome</h1>

    <p>This is a paragraph.</p>
</body>
```

Selecting an element in the Elements panel highlights the corresponding content on the page.

---

## Viewing HTML Structure

Developer Tools allow you to:

- View page elements.
- Examine nested elements.
- Explore parent-child relationships.
- View element attributes.
- Identify classes and IDs.

Example:

```html
<p class="notice">
    Important message
</p>
```

---

## Viewing Styles

Developer Tools display styles applied to the selected element.

This includes:

- Inline styles
- Internal styles
- External stylesheet rules

Example:

```html
<p style="color: red;">
    Warning!
</p>
```

---

## Editing Elements

Most browsers allow temporary changes to page content directly within Developer Tools.

Example:

```html
<h1>Welcome</h1>
```

can be temporarily changed to:

```html
<h1>Hello World</h1>
```

These changes are only visible in the current browser session and are not saved to the original website.

---

## Common Uses

Page inspection can be used to:

- Learn how websites are structured.
- View HTML elements and attributes.
- Examine CSS styling.
- Test temporary changes.
- Troubleshoot page layouts.

---

## Notes

- Changes made in Developer Tools are temporary.
- Refreshing the page restores the original content.
- Most modern browsers provide similar inspection tools.
- Developer Tools are useful for both beginners and experienced developers.

---

## Related Articles

- [[Tags & Elements]]
- [[Attributes]]
- [[Inline Styles]]
