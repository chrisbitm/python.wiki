# HTML Internal Styles

Internal styles allow CSS rules to be defined within an HTML document using the `<style>` element.

Unlike inline styles, internal styles can be applied to multiple elements throughout the same page.

---

## The `<style>` Element

Internal styles are placed inside a `<style>` element, which is typically located within the `<head>` section of an HTML document.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        h1 {
            color: blue;
        }
    </style>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

---

## Basic Example

The following example changes all `<h1>` elements on the page to blue.

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        h1 {
            color: blue;
        }
    </style>
</head>
<body>
    <h1>First Heading</h1>
    <h1>Second Heading</h1>
</body>
</html>
```

### Output

Both headings will be displayed in blue.

---

## Multiple Rules

A single `<style>` element can contain multiple CSS rules.

```html
<style>
    h1 {
        color: blue;
    }

    p {
        color: red;
    }
</style>
```

In this example:

- All `<h1>` elements appear in blue.
- All `<p>` elements appear in red.

---

## Advantages

- Can style multiple elements at once.
- Keeps styling in one location within the document.
- Reduces repetition.
- Easier to maintain than styling each element individually.

---

## Disadvantages

- Styles are limited to a single web page.
- Styles cannot be shared across multiple documents.
- Large amounts of CSS can make the HTML document difficult to maintain.

---

## Best Practices

- Place the `<style>` element within the `<head>` section.
- Group related styles together.
- Use internal styles when multiple elements on a page share the same appearance.
- Consider external stylesheets when styling multiple pages.

---

## Notes

- Internal styles use the `<style>` element.
- The `<style>` element is typically placed within the `<head>` section.
- Internal styles apply only to the current document.
- CSS rules inside a `<style>` element follow standard CSS syntax.

---

## Related Articles

- [[HTML External Stylesheets]]
- [[HTML Colors]]
- [[HTML Simple Document]]
- [[HTML Attributes]]