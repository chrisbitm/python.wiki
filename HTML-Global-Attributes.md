# HTML Global Attributes

Global attributes are attributes that can be applied to most HTML elements.

They provide additional information, behavior, identification, or accessibility features regardless of the element being used.

---

## What Are Global Attributes?

Unlike element-specific attributes, global attributes are supported by most HTML elements.

Example:

```html
<p id="message">
    Welcome
</p>
```

The `id` attribute can be applied to many different elements.

---

## Common Global Attributes

| Attribute | Purpose |
|------------|------------|
| `id` | Assigns a unique identifier. |
| `class` | Assigns one or more class names. |
| `style` | Applies inline CSS styles. |
| `title` | Provides additional information about an element. |
| `lang` | Specifies the language of the element. |
| `hidden` | Hides an element from view. |
| `tabindex` | Controls keyboard navigation order. |
| `contenteditable` | Allows users to edit an element's content. |
| `draggable` | Allows an element to be dragged. |
| `spellcheck` | Enables or disables spell checking. |
| `translate` | Controls whether content should be translated. |
| `accesskey` | Defines a keyboard shortcut. |

---

## The id Attribute

The `id` attribute assigns a unique identifier to an element.

```html
<p id="welcome">
    Welcome Message
</p>
```

IDs should be unique within a document.

---

## The class Attribute

The `class` attribute assigns one or more class names to an element.

```html
<p class="notice">
    Important Information
</p>
```

Classes are commonly used with CSS and JavaScript.

---

## The style Attribute

The `style` attribute applies inline CSS to an element.

```html
<p style="color: blue;">
    Blue Text
</p>
```

Inline styles affect only the selected element.

---

## The title Attribute

The `title` attribute provides additional information about an element.

```html
<p title="Additional Information">
    Hover over this text.
</p>
```

Many browsers display the value as a tooltip.

---

## The lang Attribute

The `lang` attribute specifies the language of an element.

```html
<p lang="fr">
    Bonjour
</p>
```

This information can assist browsers, screen readers, and search engines.

---

## The hidden Attribute

The `hidden` attribute prevents an element from being displayed.

```html
<p hidden>
    This text is hidden.
</p>
```

The element remains in the document but is not visible.

---

## The tabindex Attribute

The `tabindex` attribute controls keyboard navigation order.

```html
<input type="text" tabindex="1">

<input type="text" tabindex="2">
```

Users can move between elements using the Tab key.

---

## The contenteditable Attribute

The `contenteditable` attribute allows users to modify content directly within the browser.

```html
<p contenteditable="true">
    Edit this text.
</p>
```

Users may click and edit the content.

---

## The draggable Attribute

The `draggable` attribute allows an element to be dragged.

```html
<p draggable="true">
    Drag Me
</p>
```

This attribute is often used with JavaScript drag-and-drop functionality.

---

## The spellcheck Attribute

The `spellcheck` attribute controls spell checking.

```html
<textarea spellcheck="true"></textarea>
```

The browser may highlight misspelled words.

---

## The translate Attribute

The `translate` attribute specifies whether content should be translated.

```html
<p translate="no">
    HTML
</p>
```

Translation tools may ignore the content.

---

## The accesskey Attribute

The `accesskey` attribute defines a keyboard shortcut.

```html
<button accesskey="s">
    Save
</button>
```

The exact key combination depends on the browser and operating system.

---

## Combining Global Attributes

Multiple global attributes can be applied to the same element.

```html
<p id="notice"
   class="important"
   title="Important Notice"
   lang="en">
    Welcome
</p>
```

Each attribute serves a different purpose.

---

## Best Practices

- Use meaningful class and ID names.
- Use the `lang` attribute when appropriate.
- Avoid excessive inline styles.
- Use global attributes only when they provide value.
- Ensure attributes improve usability and accessibility.

---

## Notes

- Global attributes work with most HTML elements.
- Some global attributes improve accessibility.
- Global attributes can be combined on the same element.
- Classes and IDs are among the most commonly used global attributes.

---

## Related Articles

- [[HTML Attributes]]
- [[HTML Classes and IDs]]
- [[HTML Language Attribute]]
- [[HTML Inline Styles]]
- [[HTML Accessibility]]