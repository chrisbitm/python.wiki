# HTML Select Menus

The `<select>` element creates a drop-down list that allows users to choose one or more options from a predefined set of choices.

Select menus are commonly used in forms when users must choose from a list of available options.

---

## Basic Syntax

```html
<select>
    <option>Option 1</option>
    <option>Option 2</option>
    <option>Option 3</option>
</select>
```

The `<select>` element contains one or more `<option>` elements.

---

## Basic Example

```html
<select>
    <option>HTML</option>
    <option>CSS</option>
    <option>JavaScript</option>
</select>
```

This creates a drop-down menu with three available selections.

---

## The Option Element

The `<option>` element defines an item within the select menu.

```html
<select>
    <option>Red</option>
    <option>Green</option>
    <option>Blue</option>
</select>
```

Each option represents a choice the user can select.

---

## Using the Value Attribute

Options often include a `value` attribute.

```html
<select>
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
</select>
```

When the form is submitted, the value attribute is sent instead of the displayed text.

---

## Labels and Select Menus

Select menus should be paired with a label.

```html
<label for="language">
    Select a Language:
</label>

<select id="language">
    <option>HTML</option>
    <option>CSS</option>
    <option>JavaScript</option>
</select>
```

Labels help users understand the purpose of the control.

---

## Default Selection

The `selected` attribute specifies the default option.

```html
<select>
    <option>HTML</option>

    <option selected>
        CSS
    </option>

    <option>JavaScript</option>
</select>
```

In this example, CSS is selected when the page loads.

---

## Multiple Selections

The `multiple` attribute allows users to select more than one option.

```html
<select multiple>
    <option>HTML</option>
    <option>CSS</option>
    <option>JavaScript</option>
</select>
```

Users can select multiple options using standard keyboard controls.

---

## Visible Options

The `size` attribute controls how many options are visible at once.

```html
<select size="4">
    <option>HTML</option>
    <option>CSS</option>
    <option>JavaScript</option>
    <option>Python</option>
</select>
```

This creates a list-style selection menu instead of a traditional drop-down.

---

## Disabled Options

The `disabled` attribute prevents an option from being selected.

```html
<select>
    <option>HTML</option>

    <option disabled>
        Coming Soon
    </option>

    <option>JavaScript</option>
</select>
```

Disabled options remain visible but cannot be selected.

---

## Grouping Options

The `<optgroup>` element groups related options together.

```html
<select>
    <optgroup label="Frontend">
        <option>HTML</option>
        <option>CSS</option>
        <option>JavaScript</option>
    </optgroup>

    <optgroup label="Backend">
        <option>Python</option>
        <option>PHP</option>
        <option>Node.js</option>
    </optgroup>
</select>
```

Option groups help organize large lists into categories.

---

## Form Example

```html
<form>
    <label for="country">
        Choose a Country:
    </label>

    <br>

    <select id="country">
        <option>United States</option>
        <option>Canada</option>
        <option>Mexico</option>
    </select>

    <br><br>

    <button type="submit">
        Submit
    </button>
</form>
```

This example combines:

- A label
- A select menu
- A submit button

---

## Common Uses

Select menus are commonly used for:

- Country selection
- Language preferences
- Product options
- Categories
- Settings and configuration choices

---

## Best Practices

- Provide a descriptive label.
- Use meaningful option text.
- Group related options when lists become large.
- Use default selections only when appropriate.
- Keep option lists organized and easy to understand.

---

## Notes

- The `<select>` element creates a drop-down menu.
- The `<option>` element defines individual choices.
- The `selected` attribute specifies the default selection.
- The `multiple` attribute allows multiple selections.
- The `<optgroup>` element groups related options.

---

## Related Articles

- [[HTML Forms]]
- [[HTML Input Types]]
- [[HTML Labels]]
- [[HTML Text Areas]]
- [[HTML Buttons]]
- [[HTML Attributes]]