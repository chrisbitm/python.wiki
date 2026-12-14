# HTML Picture Element

The `<picture>` element provides multiple image sources for a single image.

It allows web browsers to select the most appropriate image based on factors such as screen size, device capabilities, and supported image formats.

---

## Why Use the Picture Element?

A standard `<img>` element displays a single image:

```html
<img src="mountains.jpg"
     alt="Mountain Landscape">
```

Every user receives the same image regardless of device or browser.

The `<picture>` element allows multiple image sources to be provided:

```html
<picture>
    <source srcset="mountains.webp">

    <img src="mountains.jpg"
         alt="Mountain Landscape">
</picture>
```

The browser chooses the best image available.

---

## Basic Syntax

```html
<picture>
    <source srcset="image.webp">

    <img src="image.jpg"
         alt="Example Image">
</picture>
```

In this example:

- The browser attempts to use the WebP image.
- If WebP is not supported, the JPEG image is used instead.

---

## The `<source>` Element

The `<source>` element specifies an alternative image source.

```html
<picture>
    <source srcset="forest.webp">

    <img src="forest.jpg"
         alt="Forest">
</picture>
```

The browser evaluates each source and chooses the most suitable one.

---

## The `<img>` Element

A `<picture>` element should always contain an `<img>` element.

```html
<img src="forest.jpg"
     alt="Forest">
```

The `<img>` element serves as a fallback when no suitable source can be selected.

It also provides:

- Alternative text
- Accessibility support
- Backward compatibility

---

## Responsive Images

The `media` attribute can be used to display different images on different screen sizes.

```html
<picture>
    <source media="(min-width: 800px)"
            srcset="desktop.jpg">

    <source media="(min-width: 500px)"
            srcset="tablet.jpg">

    <img src="mobile.jpg"
         alt="Responsive Image">
</picture>
```

### Screen Sizes

| Screen Size | Image Used |
|------------|------------|
| 800px or wider | `desktop.jpg` |
| 500px to 799px | `tablet.jpg` |
| Less than 500px | `mobile.jpg` |

This technique is commonly used in responsive web design.

---

## Modern Image Formats

The `<picture>` element is frequently used to provide newer image formats.

```html
<picture>
    <source srcset="landscape.avif"
            type="image/avif">

    <source srcset="landscape.webp"
            type="image/webp">

    <img src="landscape.jpg"
         alt="Mountain Landscape">
</picture>
```

The browser selects the first supported format.

### Browser Selection Order

1. AVIF
2. WebP
3. JPEG

This can improve performance and reduce file sizes.

---

## Art Direction

Different images can be displayed depending on the device.

```html
<picture>
    <source media="(min-width: 800px)"
            srcset="banner-wide.jpg">

    <img src="banner-mobile.jpg"
         alt="Company Banner">
</picture>
```

This technique is known as **art direction**.

Rather than simply resizing an image, a completely different image can be displayed.

---

## Combining Media Queries and Formats

The `<picture>` element can combine responsive design and modern image formats.

```html
<picture>
    <source media="(min-width: 800px)"
            srcset="hero-large.webp">

    <source media="(min-width: 500px)"
            srcset="hero-medium.webp">

    <img src="hero-small.jpg"
         alt="Hero Image">
</picture>
```

The browser automatically selects the most appropriate image.

---

## Picture vs Image

### Standard Image

```html
<img src="photo.jpg"
     alt="Photo">
```

Uses a single image source.

---

### Picture Element

```html
<picture>
    <source srcset="photo.webp">

    <img src="photo.jpg"
         alt="Photo">
</picture>
```

Provides multiple image sources and fallback options.

---

## Common Uses

The `<picture>` element is commonly used for:

- Responsive web design
- Mobile optimization
- Modern image formats
- Art direction
- Performance improvements
- Large hero images

---

## Best Practices

- Always include an `<img>` fallback element.
- Provide meaningful `alt` text.
- Use modern image formats when possible.
- Optimize image sizes for different devices.
- Use media queries when different images are needed for different screen sizes.

---

## Notes

- The `<picture>` element acts as a container for image sources.
- The `<source>` element defines alternative images.
- The `<img>` element serves as a fallback image.
- Browsers automatically select the most appropriate image.
- The `<picture>` element is commonly used in responsive web design.

---

## Related Articles

- [[HTML Images]]
- [[HTML Image Maps]]
- [[HTML Attributes]]
