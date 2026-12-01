# HTML Empty Elements

Empty elements, also known as **void elements**, do not contain content and do not require a closing tag.

Unlike most HTML elements, void elements consist of a single tag and cannot contain text or child elements.

## Common Empty Elements

| Element | Purpose |
|----------|----------|
| `<br>` | Inserts a line break. |
| `<hr>` | Inserts a thematic break or horizontal rule. |
| `<img>` | Displays an image. |
| `<input>` | Creates a form input field. |
| `<meta>` | Provides metadata about the document. |
| `<link>` | Links external resources such as stylesheets. |

---

## Line Breaks

The `<br>` element inserts a line break within text.

```html
<p>
Roses are red.<br>
Violets are blue.<br>
HTML is fun to learn.
</p>
```

### Output

```text
Roses are red.
Violets are blue.
HTML is fun to learn.
```

---

## Horizontal Rules

The `<hr>` element inserts a thematic break between sections of content.

```html
<h1>Welcome to My Blog</h1>

<p>Introduction content...</p>

<hr>

<h2>Latest Post</h2>

<p>Article content...</p>
```

The horizontal rule visually separates related sections of a document.

---

## Images

## The `<img>` Element

The `<img>` element is a void element used to display images.

```html
<img src="Mountain.jpg" alt="Snowy Mountain">
```

> For additional information, see [[Images]].

---

## HTML5 Syntax

In HTML5, void elements do not require a trailing slash.

Both examples below are valid:


```html
<br>
<hr>
<img src="mountain.jpg" alt="Mountain">
```

```html
<br />
<hr />
<img src="mountain.jpg" alt="Mountain" />
```

The trailing slash (`/`) originates from XHTML, where empty elements were required to be self-closing.

Most modern HTML5 code omits the trailing slash, but both styles are commonly encountered.

---

## Notes

- Empty elements do not contain content.
- Empty elements do not require closing tags.
- You may encounter trailing slashes in older tutorials or generated code. Both styles are valid, but consistency is recommended.

---

## Related Articles

- [[Tags & Elements]]
- [[Images]]
- [[Forms]]
- [[Advanced Skeleton]]