# HTML Forms

HTML forms allow users to enter and submit data to a website.

Forms are commonly used for:

- Contact forms
- Login pages
- Registration forms
- Search boxes
- Surveys
- Feedback forms

Data entered into a form can be processed by a web server or a web application.

---

## The `<form>` Element

The `<form>` element defines a form.

```html
<form>
</form>
```

Form controls such as text boxes, buttons, and drop-down lists are typically placed inside the `<form>` element.

---

## Basic Example

```html
<form>
    <label for="name">
        Name:
    </label>

    <input type="text" id="name">

    <button type="submit">
        Submit
    </button>
</form>
```

This example creates:

- A label
- A text input field
- A submit button

---

## Common Form Elements

| Element | Purpose |
|----------|----------|
| `<form>` | Defines a form. |
| `<input>` | Accepts user input. |
| `<label>` | Provides a caption for a form control. |
| `<textarea>` | Allows multi-line text input. |
| `<select>` | Creates a drop-down list. |
| `<button>` | Creates a clickable button. |

---

## Form Attributes

### action

The `action` attribute specifies where form data is sent.

```html
<form action="/submit-form">
```

When the form is submitted, the browser sends the data to the specified location.

---

### method

The `method` attribute specifies how form data is sent.

```html
<form action="/submit-form" method="post">
```

Common values include:

| Value | Description |
|---------|-------------|
| `get` | Sends form data as part of the URL. |
| `post` | Sends form data within the request body. |

---

## GET Example

```html
<form action="/search" method="get">
    <input type="text" name="query">

    <button type="submit">
        Search
    </button>
</form>
```

A submitted search might produce a URL similar to:

```text
/search?query=html
```

---

## POST Example

```html
<form action="/register" method="post">
    <input type="text" name="username">

    <button type="submit">
        Register
    </button>
</form>
```

The submitted data is sent within the request body instead of being added to the URL.

---

## Form Controls

Forms can contain many different types of controls.

Example:

```html
<form>
    <input type="text">

    <textarea></textarea>

    <select>
        <option>Option 1</option>
    </select>

    <button type="submit">
        Submit
    </button>
</form>
```

Each control allows users to provide information in a different way.

---

## Best Practices

- Place form controls inside a `<form>` element.
- Use labels to identify form controls.
- Choose the appropriate input type for the data being collected.
- Group related inputs together.
- Use meaningful button text.

---

## Notes

- The `<form>` element acts as a container for form controls.
- Forms can contain multiple input elements.
- The `action` attribute specifies where data is submitted.
- The `method` attribute specifies how data is submitted.
- Forms are one of the primary ways users interact with websites.

---

## Related Articles

- [[HTML Input Types]]
- [[HTML Labels]]
- [[HTML Text Areas]]
- [[HTML Select Menus]]
- [[HTML Buttons]]
- [[HTML Attributes]]