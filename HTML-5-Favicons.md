# HTML Favicons

A favicon is a small icon associated with a website.

Favicons are commonly displayed in:

- Browser tabs
- Bookmarks
- Favorites lists
- Browser history
- Mobile shortcuts

They help users identify a website quickly.

---

## What Is a Favicon?

A favicon is an image that is linked to a web page using the `<link>` element within the `<head>` section.

Example:

```html
<head>
    <link rel="icon" href="favicon.ico">
</head>
```

The browser uses the specified image as the website's icon.

---

## Basic Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>

    <link rel="icon" href="favicon.ico">
</head>
<body>
</body>
</html>
```

The favicon will typically appear in the browser tab next to the page title.

---

## Common Image Formats

Favicons can be created using several file formats.

| Format | Description |
|----------|----------|
| `.ico` | Traditional favicon format. |
| `.png` | Common modern format. |
| `.svg` | Scalable vector graphics. |
| `.jpg` | Supported by many browsers, but less common. |

---

## ICO Format

The traditional favicon format uses an `.ico` file.

```html
<link rel="icon" href="favicon.ico">
```

Many websites continue to use this format because it is widely supported.

---

## PNG Format

PNG files are commonly used because they support transparency.

```html
<link rel="icon" href="favicon.png">
```

---

## SVG Format

SVG files scale without losing quality.

```html
<link rel="icon" href="favicon.svg">
```

SVG favicons are supported by modern browsers.

---

## Specifying Sizes

The `sizes` attribute can provide icon dimensions.

```html
<link rel="icon"
      href="favicon-32x32.png"
      sizes="32x32">
```

This helps browsers choose an appropriate icon.

---

## Multiple Favicons

Multiple favicon sizes can be provided.

```html
<link rel="icon"
      href="favicon-16x16.png"
      sizes="16x16">

<link rel="icon"
      href="favicon-32x32.png"
      sizes="32x32">
```

The browser selects the most suitable icon.

---

## Apple Touch Icons

Mobile devices may use dedicated icons when a website is saved to the home screen.

```html
<link rel="apple-touch-icon"
      href="apple-touch-icon.png">
```

These icons are commonly larger than standard favicons.

---

## Example Head Section

```html
<head>
    <title>My Website</title>

    <link rel="icon"
          href="favicon.ico">

    <link rel="icon"
          href="favicon-32x32.png"
          sizes="32x32">

    <link rel="apple-touch-icon"
          href="apple-touch-icon.png">
</head>
```

This example provides multiple icon options for different devices.

---

## Common Uses

Favicons are commonly used for:

- Website branding
- Browser tabs
- Bookmarks
- Browser history
- Mobile shortcuts
- Progressive Web Apps (PWAs)

---

## Best Practices

- Use a simple, recognizable design.
- Provide multiple icon sizes when possible.
- Use transparent backgrounds when appropriate.
- Test icons across different browsers and devices.
- Keep favicon file sizes small.

---

## Notes

- Favicons are typically defined within the `<head>` section.
- The `<link>` element is used to associate a favicon with a document.
- Browsers may cache favicons aggressively.
- Favicons help users identify websites more easily.

---

## Related Articles

- [[HTML Metadata]]
- [[HTML Attributes]]
- [[HTML Simple Document]]
- [[HTML Advanced Skeleton]]