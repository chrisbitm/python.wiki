# HTML Labels

The `<label>` element provides a descriptive caption for a form control.

Labels help users understand the purpose of an input field and improve accessibility by associating text with form controls.

---

## Basic Syntax

```html
<label>Name:</label>
<input type="text">
```

The label describes the purpose of the input field.

---

## Associating a Label with an Input

The `for` attribute can be used to associate a label with a specific form control.

```html
<label for="name">
    Name:
</label>

<input type="text" id="name">
```

In this example:

- The label uses `for="name"`.
- The input uses `id="name"`.
- Both values must match.

---

## Why Use Labels?

Labels provide several benefits:

- Improve accessibility.
- Help screen readers identify form controls.
- Increase usability.
- Allow users to select inputs by clicking the label.

Example:

```html
<label for="email">
    Email Address:
</label>

<input type="email" id="email">
```

Users can click either the label or the input field.

---

## Labels and Text Inputs

```html
<label for="username">
    Username:
</label>

<input type="text" id="username">
```

This is one of the most common uses of labels.

---

## Labels and Password Inputs

```html
<label for="password">
    Password:
</label>

<input type="password" id="password">
```

Labels help users understand what information is expected.

---

## Labels and Checkboxes

Labels are especially useful with checkboxes.

```html
<input type="checkbox" id="terms">

<label for="terms">
    I agree to the Terms and Conditions
</label>
```

Users can click the text to select the checkbox.

---

## Labels and Radio Buttons

```html
<input type="radio"
       id="option1"
       name="choice">

<label for="option1">
    Option 1
</label>

<br>

<input type="radio"
       id="option2"
       name="choice">

<label for="option2">
    Option 2
</label>
```

The label makes the radio button easier to select.

---

## Wrapping Inputs with Labels

A form control can also be placed inside the label element.

```html
<label>
    Name:
    <input type="text">
</label>
```

This automatically associates the label with the input.

---

## Multiple Labels

A form may contain multiple labels.

```html
<label for="firstname">
    First Name:
</label>

<input type="text" id="firstname">

<br><br>

<label for="lastname">
    Last Name:
</label>

<input type="text" id="lastname">
```

Each form control should have a descriptive label whenever possible.

---

## Best Practices

- Use labels with form controls whenever possible.
- Match the `for` attribute to the input's `id`.
- Write clear and descriptive label text.
- Use unique IDs for each form control.
- Ensure labels are easy to understand.

---

## Notes

- The `<label>` element improves accessibility.
- Clicking a label can activate its associated form control.
- Labels work with text fields, passwords, checkboxes, radio buttons, and many other form elements.
- The `for` attribute should match the corresponding form control's `id`.

---

## Related Articles

- [[HTML Forms]]
- [[HTML Input Types]]
- [[HTML Text Areas]]
- [[HTML Select Menus]]
- [[HTML Buttons]]
- [[HTML Attributes]]