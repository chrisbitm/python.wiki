# HTML Comments

HTML comments are notes within the source code that are ignored by the browser and are not displayed on the web page. They are commonly used to explain code, organize sections of a document, and temporarily disable content during testing.

## Comment Syntax

```html
<!-- This is a comment -->
```

### Structure

| Syntax | Purpose |
|----------|----------|
| `<!--` | Begins a comment. |
| `-->` | Ends a comment. |

---

## Multi-Line Comments

Comments can span multiple lines.

```html
<!--
This is a multi-line comment.

You can use comments to explain code,
describe sections, or leave notes
for yourself and other developers.
-->
```

---

## Commenting Out Code

Comments can be used to temporarily disable HTML code without deleting it.

```html
<!--
<p>My name is Jacob and I am 10 years old.</p>
<img src="jacob.jpg" alt="School Picture" height="100">
-->

<img src="lamp.jpg" alt="A functioning lamp" height="50">
```

In this example, the browser will only display the lamp image because the paragraph and first image have been commented out.

---

## Common Uses

Comments are often used to:

- Explain complex code.
- Organize sections of a document.
- Leave notes for other developers.
- Temporarily disable code while testing.

---

## Notes

- Comments are visible in the page source but are not displayed by the browser.
- Avoid storing sensitive information in comments.
- Use comments sparingly. Too many comments can make code harder to read.

---

## Related Articles

- [[HTML Tags & Elements]]
- [[HTML Attributes]]
- [[HTML Simple Document]]