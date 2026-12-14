# HTML Anchors

The `<a>` (anchor) element creates hyperlinks. Hyperlinks allow users to navigate to other pages, websites, files, or locations within a page.

## Basic Link

The `href` attribute specifies the destination of the hyperlink.

```html
<a href="https://www.youtube.com">Visit YouTube</a>
```

### Output

Visit YouTube

---

## Placeholder Links

During development, a placeholder link can be used when the final destination is not yet available.

```html
<a href="#">Coming Soon</a>
```

Common uses include:

- Designing site navigation.
- Prototyping page layouts.
- Testing link appearance and styling.
- Creating menus before destination pages exist.

The `#` character links to the top of the current page. When used by itself, it often serves as a temporary placeholder until a final URL is available.

---

## Internal Page Links

Anchor elements can also link to specific sections within the same page.

```html
<a href="#contact">Contact Us</a>
```

```html
<section id="contact">
    <h2>Contact Us</h2>
</section>
```

When selected, the browser scrolls to the element with the matching `id` value.

## Email Links

The `mailto:` scheme can be used to create a hyperlink that opens the user's default email application.

```html
<a href="mailto:support@example.com">
    Contact Support
</a>
```

Selecting the link will typically open the user's email client with the recipient's address already populated.

---

## Email Subjects

A default subject line can be included.

```html
<a href="mailto:support@example.com?subject=Support Request">
    Contact Support
</a>
```

When the email application opens, the subject field will already contain the specified text.

---

## Email Subjects and Message Body

You can pre-populate both the subject and body of an email.

```html
<a href="mailto:support@example.com?subject=Support Request&body=Please describe your issue here.">
    Contact Support
</a>
```

This can help provide users with a template for their message.

---

## Multiple Recipients

Multiple recipients can be specified.

```html
<a href="mailto:sales@example.com,support@example.com">
    Email Sales and Support
</a>
```

## Telephone Links

The `tel:` scheme creates a clickable telephone number.

```html
<a href="tel:+12165551234">
    (216) 555-1234
</a>
```

On supported devices, selecting the link may open the device's dialing application.

Telephone links are commonly used on:

- Contact pages
- Business websites
- Mobile-friendly websites


## Opening Links in a New Tab

The `target` attribute controls where the linked page opens.

```html
<a href="https://www.youtube.com" target="_blank">
    Visit YouTube
</a>
```

### Common Values

| Value | Description |
|---------|-------------|
| `_self` | Opens the link in the current tab (default). |
| `_blank` | Opens the link in a new tab or window. |
| `_parent` | Opens the link in the parent frame. Primarily used with frames and iframes. |
| `_top` | Opens the link in the full browser window, replacing any frames or iframes. |


---

## Link Tooltips

The title attribute displays additional information when a user hovers over a link.  This information is commonly displayed as a tooltip.

```html
<a href="https://www.youtube.com"
   title="Visit the YouTube website">
    Visit YouTube
</a>
```

---

## The rel Attribute

The `rel` attribute describes the relationship between the current page and the linked resource.

### noreferrer

Prevents the destination website from receiving referrer information.

```html
<a href="https://www.youtube.com"
   rel="noreferrer">
    Visit YouTube
</a>
```

### noopener

Improves security when using `target="_blank"` by preventing the newly opened page from accessing the original page.

```html
<a href="https://www.youtube.com"
   target="_blank"
   rel="noopener">
    Visit YouTube
</a>
```

### nofollow

Indicates that search engines should not pass ranking value to the linked page.

```html
<a href="https://example.com"
   rel="nofollow">
    Visit Example
</a>
```

---

## Recommended External Link Pattern

When opening an external website in a new tab, the following pattern is commonly used:

```html
<a href="https://www.youtube.com"
   target="_blank"
   rel="noopener noreferrer">
      Visit YouTube
</a>
```

This improves both security and privacy.

---

## Best Practices

- Always provide meaningful link text.
- Avoid using "Click Here" as the visible link text whenever possible.
- Use `target="_blank"` only when opening a new tab is beneficial.
- Use `rel="noopener noreferrer"` with external links that open in a new tab.

---

## Notes

- The `<a>` element requires an `href` attribute to function as a hyperlink.
- Anchor elements can link to pages, files, email addresses, and locations within a page.
- Links can contain text, images, or other inline elements.
- `_self` is the default value and is commonly used on most websites.
- `_blank` is commonly used for external websites.


---

## Related Articles

- [[Attributes]]
- [[Simple HTML Document]]
- [[Images]]
- [[Formatting]]