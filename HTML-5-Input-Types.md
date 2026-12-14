# HTML Input Types

The `<input>` element allows users to enter data into a form.

The `type` attribute determines the kind of input control that is displayed and the type of data that can be entered.

---

## Basic Syntax

```html
<input type="text">
```

The `type` attribute specifies the behavior of the input element.

---

## Text Input

The `text` type creates a single-line text field.

```html
<input type="text">
```

Common uses include:

- Names
- Usernames
- Search terms
- General text input

---

## Password Input

The `password` type hides entered characters.

```html
<input type="password">
```

Users can enter information without displaying the actual characters.

---

## Email Input

The `email` type is intended for email addresses.

```html
<input type="email">
```

Many browsers perform basic validation to help ensure a properly formatted email address is entered.

---

## Number Input

The `number` type accepts numeric values.

```html
<input type="number">
```

Numeric controls may include increment and decrement controls.

---

## Telephone Input

The `tel` type is designed for telephone numbers.

```html
<input type="tel">
```

Mobile devices may display a numeric keypad automatically.

---

## URL Input

The `url` type is intended for website addresses.

```html
<input type="url">
```

Example:

```text
https://example.com
```

---

## Search Input

The `search` type is intended for search fields.

```html
<input type="search">
```

Browsers may display additional search-related controls.

---

## Date Input

The `date` type allows users to select a date.

```html
<input type="date">
```

Many browsers display a calendar picker.

---

## Time Input

The `time` type allows users to select a time.

```html
<input type="time">
```

---

## Date and Time Input

The `datetime-local` type allows users to select both a date and time.

```html
<input type="datetime-local">
```

---

## Checkbox Input

The `checkbox` type allows users to select multiple options.

```html
<input type="checkbox"> HTML
<br>
<input type="checkbox"> CSS
<br>
<input type="checkbox"> JavaScript
```

Users may select any number of checkboxes.

---

## Radio Buttons

The `radio` type allows users to select a single option from a group.

```html
<input type="radio" name="gender"> Option 1
<br>

<input type="radio" name="gender"> Option 2
```

Only one radio button within a group can be selected at a time.

---

## Color Picker

The `color` type displays a color selection tool.

```html
<input type="color">
```

Users can select a color using the browser's color picker.

---

## Range Slider

The `range` type creates a slider control.

```html
<input type="range">
```

The user selects a value by moving the slider.

---

## File Upload

The `file` type allows users to select files from their device.

```html
<input type="file">
```

Common uses include:

- Image uploads
- Document uploads
- Attachments

---

## Hidden Input

The `hidden` type stores data that is not visible to the user.

```html
<input type="hidden" value="12345">
```

Hidden fields are commonly used by web applications to store information needed during form submission.

---

## Submit Button

The `submit` type submits a form.

```html
<input type="submit" value="Submit">
```

---

## Reset Button

The `reset` type restores form fields to their default values.

```html
<input type="reset">
```

---

## Button Input

The `button` type creates a generic button.

```html
<input type="button" value="Click Me">
```

This type is commonly used with JavaScript.

---

## Common Attributes

Input elements often use additional attributes.

| Attribute | Purpose |
|------------|------------|
| `name` | Identifies the form field. |
| `value` | Specifies the field value. |
| `placeholder` | Displays instructional text. |
| `required` | Requires input before submission. |
| `readonly` | Prevents modification. |
| `disabled` | Disables user interaction. |
| `checked` | Pre-selects radio buttons and checkboxes. |

Example:

```html
<input type="text"
       placeholder="Enter your name"
       required>
```

---

## Best Practices

- Choose the most appropriate input type for the data being collected.
- Use labels to identify form controls.
- Use validation attributes when appropriate.
- Group related controls together.
- Provide clear instructions to users.

---

## Notes

- The `<input>` element is a void element.
- Different input types provide different user experiences.
- Modern browsers provide built-in validation for some input types.
- Not all browsers support every input type equally.

---

## Related Articles

- [[HTML Forms]]
- [[HTML Labels]]
- [[HTML Text Areas]]
- [[HTML Select Menus]]
- [[HTML Buttons]]
- [[HTML Attributes]]