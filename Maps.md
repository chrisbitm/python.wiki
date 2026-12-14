# HTML Image Maps

HTML image maps allow specific areas of an image to function as clickable hyperlinks.

Unlike a normal image link, image maps can contain multiple clickable regions that link to different destinations.

---

## What Is an Image Map?

An image map consists of:

- An image (`<img>`)
- A map (`<map>`)
- One or more clickable areas (`<area>`)

Together, these elements create regions within an image that users can select.

---

## Basic Example

```html
<img src="computer.jpg"
     alt="Computer Accessories"
     usemap="#computer-map">

<map name="computer-map">
    <area shape="rect"
          coords="34,44,270,350"
          href="computer.html"
          alt="Computer">

    <area shape="rect"
          coords="290,172,333,250"
          href="phone.html"
          alt="Phone">

    <area shape="circle"
          coords="337,300,44"
          href="coffee.html"
          alt="Coffee Mug">
</map>
```

In this example:

- The image is displayed using the `<img>` element.
- The `usemap` attribute connects the image to the map.
- Each `<area>` element defines a clickable region.

---

## The usemap Attribute

The `usemap` attribute associates an image with a map.

```html
<img src="map.jpg"
     usemap="#world-map">
```

The value must begin with a hash (`#`) and match the map's `name` attribute.

```html
<map name="world-map">
</map>
```

---

## The `<map>` Element

The `<map>` element contains the clickable areas for an image.

```html
<map name="example-map">

</map>
```

Each image map requires a unique name.

---

## The `<area>` Element

The `<area>` element defines a clickable region within the image.

```html
<area shape="rect"
      coords="0,0,100,100"
      href="page.html">
```

The `<area>` element is a void element and does not require a closing tag.

---

## Shapes

Image maps support several shapes.

### Rectangle

```html
<area shape="rect"
      coords="34,44,270,350"
      href="computer.html">
```

Rectangle coordinates:

```text
left,top,right,bottom
```

---

### Circle

```html
<area shape="circle"
      coords="337,300,44"
      href="coffee.html">
```

Circle coordinates:

```text
center-x,center-y,radius
```

---

### Polygon

```html
<area shape="poly"
      coords="140,121,181,116,204,160,290,203"
      href="region.html">
```

A polygon uses multiple coordinate pairs to create an irregular shape.

---

## Alternative Text

The `alt` attribute should be provided for accessibility.

```html
<area shape="rect"
      coords="34,44,270,350"
      href="computer.html"
      alt="Computer">
```

Screen readers use this text to describe the clickable area.

---

## Opening Links in a New Tab

The `target` attribute may also be used.

```html
<area shape="rect"
      coords="34,44,270,350"
      href="computer.html"
      target="_blank"
      alt="Computer">
```

The linked page opens in a new tab or window.

---

## Example Layout

```text
┌─────────────────────┐
│                     │
│     Computer        │
│                     │
├─────────┬───────────┤
│ Phone   │ Mug       │
└─────────┴───────────┘
```

Each region can direct users to a different page.

---

## Common Uses

Image maps are commonly used for:

- Site navigation
- Interactive diagrams
- Building maps
- Floor plans
- Educational graphics
- Product showcases

---

## Best Practices

- Provide meaningful alternative text.
- Use image maps only when they improve usability.
- Ensure clickable regions are large enough to select.
- Test image maps on different devices.
- Consider accessibility when designing interactive images.

---

## Notes

- Image maps allow multiple hyperlinks within a single image.
- The `usemap` attribute connects an image to a map.
- The `<map>` element contains clickable regions.
- The `<area>` element defines clickable shapes.
- Modern websites often use CSS and JavaScript alternatives for complex interactive graphics.

---

## Related Articles

- [[HTML Images]]
- [[HTML Anchors]]
- [[HTML Attributes]]
- [[HTML Empty Elements (Void Elements)]]