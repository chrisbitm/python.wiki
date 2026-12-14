# CSS Anchor States

CSS Anchor States control how hyperlinks appear and behave based on user interaction.

Using pseudo-classes, links can be styled differently depending on whether they have been visited, are being hovered over, or are currently active.

---

## What Are Anchor States?

Anchor states allow developers to apply styles to links in different situations.

Example:

```css
a:link {
    color: blue;
}
```

This rule applies only to unvisited hyperlinks.

---

## The :link State

The `:link` pseudo-class targets hyperlinks that have not yet been visited.

```css
a:link {
    color: blue;
}
```

### Example

```html
https://example.comVisit Example</a>
```

```css
a:link {
    color: blue;
}
```

Unvisited links will appear blue.

---

## The :visited State

The `:visited` pseudo-class targets hyperlinks that have already been visited by the user.

```css
a:visited {
    color: purple;
}
```

### Example

```css
a:visited {
    color: purple;
}
```

Visited links will appear purple.

---

## The :hover State

The `:hover` pseudo-class targets an element when a pointing device is positioned over it.

```css
a:hover {
    color: red;
}
```

### Example

```css
a:hover {
    color: red;
}
```

When the mouse pointer moves over the link, the color changes to red.

---

## The :active State

The `:active` pseudo-class targets a link while it is being activated, such as during a mouse click.

```css
a:active {
    color: green;
}
```

### Example

```css
a:active {
    color: green;
}
```

The link briefly appears green while it is being selected.

---

## Styling Multiple States

Multiple anchor states can be styled together.

```css
a:link {
    color: blue;
}

a:visited {
    color: purple;
}

a:hover {
    color: red;
}

a:active {
    color: green;
}
```

---

## Recommended Order

Anchor states should generally be declared in the following order:

```css
a:link
a:visited
a:hover
a:active
```

A common way to remember this sequence is:

```text
LVHA

Link
Visited
Hover
Active
```

Following this order helps ensure that styles are applied correctly.

---

## Text Decoration Example

Anchor states can be used for more than color.

```css
a:link {
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

In this example:

- Normal links do not display an underline.
- An underline appears when the user hovers over the link.

---

## Background Color Example

```css
a:hover {
    background-color: yellow;
}
```

Hovering over the link highlights it with a yellow background.

---

## Navigation Menu Example

```css
a:link {
    color: black;
    text-decoration: none;
}

a:visited {
    color: black;
}

a:hover {
    color: blue;
}

a:active {
    color: red;
}
```

This style pattern is commonly used in navigation menus.

---

## Best Practices

- Ensure sufficient color contrast for readability.
- Provide visual feedback when users interact with links.
- Do not rely solely on color to indicate link states.
- Test link appearance using keyboard and mouse navigation.
- Follow a consistent link style throughout the website.

---

## Notes

- Anchor states are created using CSS pseudo-classes.
- The most common anchor states are `:link`, `:visited`, `:hover`, and `:active`.
- Multiple states can be styled independently.
- Some browser restrictions apply to `:visited` styling for privacy reasons.

---

## Related Articles

- [[HTML Anchors]]
- [[HTML Inline Styles]]
- [[HTML Internal Styles]]
- [[HTML External Stylesheets]]
- [[CSS Introduction]]