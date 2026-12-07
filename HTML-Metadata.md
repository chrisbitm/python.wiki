# HTML Metadata

Metadata is information about an HTML document that is not displayed directly on the web page.

Metadata provides information to web browsers, search engines, and other applications about how a page should be interpreted and handled.

Metadata is typically placed within the `<head>` section of an HTML document.

---

## What Is Metadata?

Metadata is data that describes other data.

Examples include:

- Character encoding
- Page descriptions
- Keywords
- Author information
- Viewport settings
- Search engine information

Example:

```html
<head>
    <meta charset="UTF-8">
</head>
```

---

## The `<meta>` Element

The `<meta>` element is used to define metadata about a document.

```html
<meta name="description" content="Learn HTML basics.">
```

The `<meta>` element is a void element and does not require a closing tag.

---

## Character Encoding

The `charset` attribute specifies the character encoding used by the document.

```html
<meta charset="UTF-8">
```

UTF-8 supports most characters and symbols used throughout the world.

### Why It Matters

Without the correct character encoding, some characters may appear incorrectly.

Example:

```text
Café
```

could display incorrectly if the wrong encoding is used.

---

## Page Description

The `description` metadata provides a summary of a web page.

```html
<meta name="description"
      content="An introduction to HTML for beginners.">
```

Search engines may use this description when displaying search results.

---

## Keywords

The `keywords` metadata defines words or phrases related to the page.

```html
<meta name="keywords"
      content="HTML, CSS, JavaScript, Web Development">
```

Historically, search engines used keywords heavily, but modern search engines place much less emphasis on them.

---

## Author Information

The `author` metadata specifies the document's author.

```html
<meta name="author"
      content="John Smith">
```

This information may be used by search engines and other tools.

---

## Viewport Settings

Viewport metadata helps web pages display correctly on mobile devices.

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

### Common Values

| Value | Description |
|---------|-------------|
| `width=device-width` | Sets the page width to the device width. |
| `initial-scale=1.0` | Sets the initial zoom level. |

This metadata is commonly used on modern responsive websites.

---

## Refreshing a Page

The `refresh` metadata can automatically reload or redirect a page.

### Refresh the Current Page

```html
<meta http-equiv="refresh"
      content="30">
```

The page refreshes every 30 seconds.

### Redirect to Another Page

```html
<meta http-equiv="refresh"
      content="5;url=https://example.com">
```

The browser redirects to another page after 5 seconds.

---

## Common Metadata Example

```html
<head>
    <meta charset="UTF-8">

    <meta name="description"
          content="An introduction to HTML">

    <meta name="author"
          content="John Smith">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>HTML Tutorial</title>
</head>
```

---

## Best Practices

- Place metadata within the `<head>` element.
- Use UTF-8 character encoding.
- Provide meaningful page descriptions.
- Include viewport metadata for mobile-friendly pages.
- Keep metadata accurate and up to date.

---

## Notes

- Metadata is not normally displayed on the page.
- Metadata is typically stored within the `<head>` section.
- Search engines may use metadata when indexing content.
- Browsers use metadata to help determine how a page should be rendered.

---

## Related Articles

- [[HTML Simple Document]]
- [[HTML Language Attribute]]
- [[HTML Attributes]]
- [[HTML Favicons]]
- [[HTML Advanced Skeleton]]