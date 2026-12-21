# CSS Class Selectors and ID Selectors

CSS class and ID selectors allow styles to be applied to specific HTML elements.

These selectors target elements using the HTML `class` and `id` attributes.

---

## Class Selectors

A class selector targets elements that share the same class name.

### Syntax

```css
.class-name {
    property: value;
}
```

Example:

```css
.warning {
    color: red;
}
```

```html
<p class="warning">
    Warning Message
</p>
```

The paragraph displays red text.

---

## Multiple Elements

Classes can be applied to multiple elements.

### HTML

```html
<p class="warning">
    Message One
</p>

<p class="warning">
    Message Two
</p>
```

### CSS

```css
.warning {
    color: red;
}
```

Both elements receive the same style.

---

## Multiple Classes

An element may contain multiple classes.

### HTML

```html
<p class="warning important">
    Important Message
</p>
```

### CSS

```css
.warning {
    color: red;
}

.important {
    font-weight: bold;
}
```

Both styles are applied.

---

## ID Selectors

An ID selector targets a specific element.

### Syntax

```css
#id-name {
    property: value;
}
```

Example:

```css
#welcome {
    color: blue;
}
```

```html
<p id="welcome">
    Welcome Message
</p>
```

The style applies only to the matching ID.

---

## ID Example

### HTML

```html
<div id="main-content">
    Main Content
</div>
```

### CSS

```css
#main-content {
    width: 100%;
}
```

Only that element is affected.

---

## Class vs ID Selectors

### Class Selector

```css
.notice {
    color: green;
}
```

Targets:

```html
<p class="notice">
```

Multiple elements may share the same class.

---

### ID Selector

```css
#notice {
    color: green;
}
```

Targets:

```html
<p id="notice">
```

Should only match one element.

---

## Combining Selectors

### Element and Class

```css
p.warning {
    color: red;
}
```

Only paragraphs with the warning class are selected.

---

### Element and ID

```css
div#main-content {
    width: 100%;
}
```

Only the div with the specified ID is selected.

---

## CSS Specificity

ID selectors are more specific than class selectors.

Example:

```css
.notice {
    color: blue;
}

#notice {
    color: red;
}
```

```html
<p id="notice" class="notice">
    Message
</p>
```

The ID selector takes precedence.

The text appears red.

---

## Common Uses

Classes are commonly used for:

- Shared styles
- Reusable layouts
- Navigation menus
- Buttons
- Typography

IDs are commonly used for:

- Unique page sections
- Layout containers
- JavaScript interactions
- Internal navigation targets

---

## Best Practices

- Use classes for reusable styles.
- Use IDs for unique elements.
- Avoid relying on IDs for general styling.
- Choose descriptive names.
- Keep selectors organized and readable.

---

## Notes

- Class selectors begin with a period (`.`).
- ID selectors begin with a hash (`#`).
- Multiple elements may share a class.
- IDs should be unique within a document.
- ID selectors are more specific than class selectors.

---

## Related Articles

- [[HTML Classes and IDs]]
- [[CSS Selectors]]
- [[CSS Anchor States]]
- [[HTML Attributes]]