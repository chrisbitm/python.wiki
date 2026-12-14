# CSS Background Images

The `background-image` property displays an image behind an HTML element.

Background images are commonly used for page backgrounds, decorative graphics, banners, and hero sections.

---

## Basic Syntax

```css
selector {
    background-image: url("image.jpg");
}
```

Example:

```css
body {
    background-image: url("background.jpg");
}
```

The image will appear behind the content of the page.

---

## Background Image vs Image Element

Background images and image elements serve different purposes.

### Background Image

```css
background-image: url("background.jpg");
```

Used for visual presentation and decoration.

---

### Image Element

```html
<img src="photo.jpg" alt="Photo">
```

Used for actual document content.

---

## Applying a Background Image

Background images can be applied to any element.

```css
div {
    background-image: url("mountains.jpg");
}
```

Only the selected element receives the background image.

---

## Multiple Background Images

More than one image can be applied to an element.

```css
div {
    background-image:
        url("overlay.png"),
        url("background.jpg");
}
```

Images are layered from top to bottom.

---

## Background Repeat

By default, background images repeat.

```css
body {
    background-image: url("tile.png");
}
```

### Prevent Repeating

```css
body {
    background-image: url("tile.png");
    background-repeat: no-repeat;
}
```

---

## Background Position

The `background-position` property controls where the image appears.

```css
background-position: center;
```

Common values include:

| Value | Description |
|---------|-------------|
| `left` | Aligns the image to the left. |
| `center` | Centers the image. |
| `right` | Aligns the image to the right. |
| `top` | Aligns the image to the top. |
| `bottom` | Aligns the image to the bottom. |

---

## Background Size

The `background-size` property controls the size of the image.

### Cover

```css
background-size: cover;
```

The image fills the available space while maintaining its aspect ratio.

---

### Contain

```css
background-size: contain;
```

The entire image remains visible while maintaining its aspect ratio.

---

## Hero Banner Example

```css
.hero {
    background-image: url("hero.jpg");
    background-size: cover;
    background-position: center;
    height: 500px;
}
```

This creates a large banner image that fills its container.

---

## Common Uses

Background images are commonly used for:

- Website backgrounds
- Hero banners
- Decorative graphics
- Textures and patterns
- Landing pages
- Promotional sections

---

## Best Practices

- Use optimized image files.
- Avoid excessively large images.
- Ensure text remains readable over background images.
- Use background images for decoration rather than important content.
- Use the `<img>` element when an image is part of the page's content.

---

## Notes

- Background images are a CSS feature.
- The `background-image` property uses the `url()` function.
- Background images are considered presentation, not content.
- Screen readers generally ignore background images.

---

## Related Articles

- [[CSS Colors]]
- [[CSS Background Colors]]
- [[HTML Images]]
- [[HTML Picture Element]]