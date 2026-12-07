# HTML External Stylesheets

External stylesheets allow CSS rules to be stored in a separate file and shared across multiple HTML documents.

This helps keep content and presentation separate while making websites easier to maintain.

---

## Linking an External Stylesheet

External stylesheets are linked to an HTML document using the `<link>` element within the `<head>` section.

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

In this example:

- `rel="stylesheet"` specifies that the linked file is a stylesheet.
- `href="styles.css"` specifies the location of the stylesheet.

---

## Creating the Stylesheet

CSS rules are stored in a separate file using the `.css` extension.

### styles.css

```css
h1 {
    color: blue;
}
```

The HTML document loads the stylesheet and applies the styles to matching elements.

---

## Basic Example

### index.html

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>First Heading</h1>
    <h1>Second Heading</h1>
</body>
</html>
```

### styles.css

```css
h1 {
    color: blue;
}
```

### Output

Both headings will appear in blue.

---

## Multiple Style Rules

A single external stylesheet can contain multiple CSS rules.

```css
h1 {
    color: blue;
}

p {
    color: red;
}

body {
    background-color: lightgray;
}
```

All linked pages will use these styles.

---

## Stylesheet Locations

### Same Directory

```html
<link rel="stylesheet" href="styles.css">
```

The stylesheet is located in the same directory as the HTML document.

---

### Subdirectory

```html
<link rel="stylesheet" href="css/styles.css">
```

The stylesheet is located within the `css` folder.

---

### External URL

```html
<link rel="stylesheet"
      href="https://example.com/styles.css">
```

The stylesheet is loaded from an external location.

---

## Advantages

- Styles can be shared across multiple pages.
- Makes websites easier to maintain.
- Reduces duplicated code.
- Keeps ect file paths can prevent styles from loading.
- Managing multiple stylesheets can become complex on larger websites.

---

## Best Practices

- Store stylesheets in a dedicated folder such as `css/`.
- Use meaningful filenames.
- Keep related styles organized together.
- Reuse styles across multiple pages whenever possible.
- Link stylesheets within the `<head>` section of the document.

---

## Notes

- External stylesheets use the `.css` file extension.
- The `<link>` element connects a stylesheet to an HTML document.
- Multiple HTML pages can use the same stylesheet.
- Changes to a stylesheet affect all pages that use it.

---

## Related Articles

- [[HTML Internal Styles]]
- [[HTML Colors]]
- [[HTML Attributes]]
- [[HTML Simple Document]]