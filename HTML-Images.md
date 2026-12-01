# HTML Images

The `<img>` element is used to display images on a web page.

## Basic Syntax

```html
<img src="sonic.jpg" alt="Sega Mascot Circa 1991">
```

### Attribute Reference

| Attribute | Description |
|------------|-------------|
| `src` | Specifies the path or URL of the image. |
| `alt` | Provides alternative text for accessibility and when the image cannot be displayed. |
| `width` | Defines the width of the image. |
| `height` | Defines the height of the image. |

---

## Image Sources

Images can be loaded using either relative paths or absolute URLs.

### Relative Paths

```html
<img src="sonic.jpg">
```

```html
<img src="images/sonic.jpg">
```

Relative paths point to files stored within the website's directory structure.

---

### Absolute URLs

```html
<img src="https://example.com/images/sonic.jpg">
```

Absolute URLs point to images hosted on another location or website.

---

## Alternative Text

The `alt` attribute provides a text description of the image.

```html
<img src="sonic.jpg" alt="Sonic the Hedgehog">
```

Alternative text is important because:

- Screen readers use it to describe images.
- It is displayed when an image cannot be loaded.
- It improves accessibility.

### Example

If the image cannot be displayed:

```text
[Sonic the Hedgehog]
```

may be shown in place of the image.

---

## Image Dimensions

The `width` and `height` attributes define the size of an image.

```html
<img src="sonic.jpg"
     alt="Sonic the Hedgehog"
     width="500"
     height="300">
```

### Notes

- Dimensions are typically measured in pixels.
- Specifying dimensions helps the browser reserve space before the image loads.
- Incorrect dimensions may distort the image.

---

## Preserving Aspect Ratio

To avoid image distortion, maintain the original aspect ratio of the image.

For example:

```html
<img src="sonic.jpg"
     alt="Sonic the Hedgehog"
     width="500">
```

The browser can automatically calculate the corresponding height.

---

## Best Practices

- Always provide meaningful `alt` text.
- Use appropriately sized images.
- Avoid stretching images beyond their original dimensions.
- Store images in a dedicated folder such as `images/`.
- Use relative paths whenever possible.

---

## Notes

- The `<img>` element is a void element.
- Images can be local files or hosted on external websites.
- Screen readers rely on the `alt` attribute to describe images.
- Image appearance can be further customized using CSS.

---

## Related Articles

- [[Attributes]]
- [[Empty Elements (Void Elements)]]
- [[Anchors]]
