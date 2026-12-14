# HTML Text Areas

The `<textarea>` element creates a multi-line text input field.

Unlike most `<input>` elements, a text area allows users to enter multiple lines of text and is commonly used for comments, messages, descriptions, and feedback.

---

## Basic Syntax

```html
<textarea></textarea>
```

The opening and closing tags define the text area element.

---

## Basic Example

```html
<textarea>
Enter your comments here...
</textarea>
```

Users can type multiple lines of text inside the text area.

---

## Rows and Columns

The `rows` and `cols` attributes specify the visible size of a text area.

```html
<textarea rows="5" cols="40"></textarea>
```

### Attributes

| Attribute | Description |
|------------|-------------|
| `rows` | Specifies the visible number of lines. |
| `cols` | Specifies the visible number of characters per line. |

---

## Placeholder Text

The `placeholder` attribute provides instructional text when the field is empty.

```html
<textarea placeholder="Enter your message here..."></textarea>
```

The placeholder disappears when the user begins typing.

---

## Required Text Areas

The `required` attribute prevents form submission until content has been entered.

```html
<textarea required></textarea>
```

This helps ensure that users provide necessary information.

---

## Default Content

Content can be placed between the opening and closing tags to provide a default value.

```html
<textarea>
This is the default text.
</textarea>
```

The text is displayed when the page loads.

---

## Read-Only Text Areas

The `readonly` attribute allows users to view content without modifying it.

```html
<textarea readonly>
This content cannot be changed.
</textarea>
```

Users can select and copy the text, but they cannot edit it.

---

## Disabled Text Areas

The `disabled` attribute prevents user interaction.

```html
<textarea disabled>
This content is unavailable.
</textarea>
```

Disabled controls cannot be modified or submitted.

---

## Form Example

```html
<form>
    <label for="message">
        Message:
    </label>

    <br>

    <textarea id="message"
              rows="5"
              cols="40"
              placeholder="Enter your message here...">
    </textarea>

    <br><br>

    <button type="submit">
        Submit
    </button>
</form>
```

This example combines:

- A label
- A text area
- A submit button

---

## Common Uses

Text areas are commonly used for:

- Contact forms
- Feedback forms
- Support requests
- Product reviews
- User comments
- Message boxes

---

## Best Practices

- Provide a descriptive label.
- Use placeholder text when additional guidance is helpful.
- Choose an appropriate size for the expected content.
- Use the `required` attribute when input is mandatory.
- Avoid making text areas unnecessarily large.

---

## Notes

- The `<textarea>` element allows multi-line text input.
- Unlike `<input>`, the `<textarea>` element uses both opening and closing tags.
- Text between the opening and closing tags becomes the default value.
- Text areas are commonly paired with labels and forms.

---

## Related Articles

- [[HTML Forms]]
- [[HTML Input Types]]
- [[HTML Labels]]
- [[HTML Select Menus]]
- [[HTML Buttons]]
- [[HTML Attributes]]