# HTML Iframes

The `<iframe>` element embeds another web page or document within the current web page.

Iframes are commonly used to display external websites, maps, videos, and other web content.

---

## Basic Syntax

```html
<iframe src="https://example.com"></iframe>
```

The `src` attribute specifies the page or resource to display.

---

## Basic Example

```html
<iframe src="https://example.com"></iframe>
```

The browser displays the specified page inside the iframe.

---

## The src Attribute

The `src` attribute identifies the content to display.

```html
<iframe src="https://example.com"></iframe>
```

The browser loads the specified resource within the frame.

---

## Width and Height

The `width` and `height` attributes control the size of the iframe.

```html
<iframe
    src="https://example.com"
    width="600"
    height="400">
</iframe>
```

The iframe displays at 600 pixels wide and 400 pixels tall.

---

## Border Styling

Borders can be controlled using CSS.

```html
<iframe
    src="https://example.com"
    style="border: 1px solid black;">
</iframe>
```

Or:

```css
iframe {
    border: 1px solid black;
}
```

---

## Embedding Another HTML Page

An iframe can display another page within the same website.

```html
<iframe src="about.html"></iframe>
```

This loads the `about.html` page inside the iframe.

---

## Using a Title

The `title` attribute improves accessibility.

```html
<iframe
    src="https://example.com"
    title="Example Website">
</iframe>
```

Screen readers use the title to describe the iframe's content.

---

## Loading YouTube Videos

Iframes are commonly used to embed videos.

```html
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video">
</iframe>
```

The video appears directly within the page.

---

## Embedding Google Maps

Iframes are frequently used to embed maps.

```html
<iframe
    src="MAP_URL"
    width="600"
    height="450">
</iframe>
```

This displays an interactive map inside the page.

---

## Removing Scrollbars

Some embedded content may display scrollbars.

```html
<iframe
    src="example.html"
    width="500"
    height="300">
</iframe>
```

Scrollbar behavior is generally controlled by the browser and the embedded content itself.

---

## Targeting an Iframe with Links

Links can load content into an iframe.

### HTML

```html
<iframe name="content-frame"></iframe>

<a href="about.html" target="content-frame">
    About
</a>
```

When selected, the link loads its content into the iframe.

---

## Common Uses

Iframes are commonly used for:

- Embedded videos
- Interactive maps
- Documentation previews
- Embedded applications
- Third-party widgets
- External website content

---

## Security Considerations

Some websites prevent themselves from being displayed inside iframes.

Example:

```html
<iframe src="https://example.com"></iframe>
```

If the website blocks iframe embedding, the content will not display.

This behavior helps protect websites from certain security risks.

---

## Best Practices

- Always provide a meaningful `title` attribute.
- Specify an appropriate width and height.
- Use iframes only when embedding external content is necessary.
- Test embedded content across multiple devices.
- Be aware that some websites restrict iframe usage.

---

## Notes

- The `<iframe>` element embeds another document within a page.
- The `src` attribute specifies the embedded content.
- The `title` attribute improves accessibility.
- Iframes are commonly used for videos and maps.
- Some websites intentionally block iframe embedding.

---

## Related Articles

- [[HTML Anchors]]
- [[HTML Images]]
- [[HTML Attributes]]
- [[HTML Global Attributes]]
- [[HTML Simple Document]]