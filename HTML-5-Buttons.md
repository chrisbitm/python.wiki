# HTML Buttons

The `<button>` element creates a clickable button.

Buttons are commonly used in forms, but they can also be used elsewhere on a web page to perform actions such as opening menus, displaying content, or triggering JavaScript functionality.

---

## Basic Syntax

```html
<button>
    Click Me
</button>
```

The button displays its content as clickable text.

---

## Basic Example

```html
<button>
    Submit
</button>
```

The browser displays a clickable button labeled "Submit".

---

## Buttons in Forms

Buttons are commonly used inside forms.

```html
<form>
    <button type="submit">
        Submit
    </button>
</form>
```

Selecting the button submits the form.

---

## Button Types

The `type` attribute controls button behavior.

### Submit Button

```html
<button type="submit">
    Submit
</button>
```

Submits the form data.

---

### Reset Button

```html
<button type="reset">
    Reset
</button>
```

Restores form controls to their default values.

---

### Generic Button

```html
<button type="button">
    Click Me
</button>
```

Performs no action by itself but is commonly used with JavaScript.

---

## Buttons Outside Forms

Buttons do not have to be placed inside a form.

```html
<button>
    Open Menu
</button>
```

Outside of forms, buttons are commonly used for:

- Navigation menus
- Dialog boxes
- Showing or hiding content
- Media controls
- JavaScript interactions

---

## Button Content

Buttons can contain more than plain text.

### Text and Formatting

```html
<button>
    <strong>Save</strong>
</button>
```

---

### Images

```html
<button>
    save.png
</button>
```

Buttons may contain images and other inline elements.

---

## Disabled Buttons

The `disabled` attribute prevents user interaction.

```html
<button disabled>
    Unavailable
</button>
```

The button remains visible but cannot be selected.

---

## Autofocus

The `autofocus` attribute automatically places focus on a button when the page loads.

```html
<button autofocus>
    Start
</button>
```

Only one element on a page should typically use `autofocus`.

---

## Button Example

```html
<form>
    <label for="name">
        Name:
    </label>

    <input type="text" id="name">

    <br><br>

    <button type="submit">
        Submit
    </button>

    <button type="reset">
        Reset
    </button>
</form>
```

This example creates:

- A text input
- A submit button
- A reset button

---

## Buttons vs Links

Buttons and links serve different purposes.

### Button

```html
<button>
    Save Changes
</button>
```

Use a button when performing an action.

---

### Link

```html
<a href="contact.html">
    Contact Us
</a>
```

Use a link when navigating to another page or resource.

---

## Common Uses

Buttons are commonly used for:

- Form submission
- Resetting forms
- Opening menus
- Launching dialogs
- Triggering JavaScript actions
- Media controls
- User interface interactions

---

## Best Practices

- Use clear and descriptive button text.
- Choose the appropriate button type.
- Use buttons for actions and links for navigation.
- Avoid vague labels such as "Click Here."
- Disable buttons only when necessary.

---

## Notes

- The `<button>` element creates a clickable button.
- Buttons can be used both inside and outside forms.
- The default button type is typically `submit` when placed inside a form.
- Buttons can contain text, images, and other inline content.
- Buttons are commonly styled using CSS.

---

## Related Articles

- [[HTML Forms]]
- [[HTML Input Types]]
- [[HTML Labels]]
- [[HTML Text Areas]]
- [[HTML Select Menus]]
- [[HTML Anchors]]
- [[HTML Attributes]]