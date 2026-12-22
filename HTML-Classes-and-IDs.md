# HTML Classes and IDs

The `class` and `id` attributes are used to identify HTML elements.

They allow elements to be grouped, styled, targeted by JavaScript, and referenced within a document.

---

## Defining a Class

In order to define a Class, type a period followed by a descriptive name.  Then put CSS Rules inside Curly Braces `{ }` followed by a semi-colon `;` to doctorate appending rules.

```CSS
.warning {
    color: red;
}

.important {
    font-weight: bold;
}
```
---

## The class Attribute

The `class` attribute assigns one or more class names to an element.

```html
<p class="warning">
    Warning Message
</p>
```

Classes are commonly used to identify groups of similar elements.

---

## Why Use Classes?

Classes allow multiple elements to share the same identifier.

```html
<p class="warning">
    Warning Message
</p>

<p class="warning">
    Another Warning
</p>

<p class="warning">
    Final Warning
</p>
```

All three elements belong to the same class.

---

## Multiple Classes

An element may have multiple classes.

```html
<p class="warning important">
    Important Warning
</p>
```

Each class name is separated by a space.

---

## The id Attribute

The `id` attribute assigns a unique identifier to an element.

```html
<p id="message">
    Welcome
</p>
```

Unlike classes, IDs should be unique within a document.

---

## Why Use IDs?

IDs make it possible to identify a specific element.

```html
<div id="main-content">
    Main Content
</div>
```

Common uses include:

- Navigation
- JavaScript interactions
- Styling
- Internal page links

---

## Internal Page Links

IDs can be used to create links to specific locations within a page.

```html
<a href="#contact">
    Contact Us
</a>
```

```html
<section id="contact">
    Contact Information
</section>
```

Selecting the link scrolls the browser to the matching element.

---

## Class vs ID

| Attribute | Purpose |
|------------|------------|
| `class` | Identifies a group of elements. |
| `id` | Identifies a single unique element. |

### Class Example

```html
<p class="notice">
    Message One
</p>

<p class="notice">
    Message Two
</p>
```

Multiple elements share the same class.

---

### ID Example

```html
<p id="welcome">
    Welcome Message
</p>
```

The ID should only appear once within the document.

---

## Naming Conventions

Class and ID names should be meaningful.

### Good Examples

```html
class="warning"

id="main-content"

class="navigation"
```

### Poor Examples

```html
class="x"

id="abc"

class="test"
```

---

## Best Practices

- Use classes for groups of related elements.
- Use IDs for unique elements.
- Choose meaningful names.
- Avoid duplicate IDs.
- Keep names simple and descriptive.

---

## Notes

- The `class` attribute can be used on multiple elements.
- The `id` attribute should be unique within a document.
- Classes and IDs are commonly used with CSS and JavaScript.
- IDs can also be used for internal page navigation.

---

## Related Articles

- [[HTML Attributes]]
- [[HTML Anchors]]
- [[HTML DIV Elements]]
- [[HTML Span Element]]
- [[CSS Class Selectors]]
- [[CSS ID Selectors]]