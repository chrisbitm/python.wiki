# HTML Ordered Lists

The `<ol>` element creates an ordered list.

Ordered lists display items in a specific sequence and automatically number each item.

They are commonly used for instructions, rankings, procedures, and step-by-step guides.

---

## Basic Syntax

```html
<ol>
    <li>First Item</li>
    <li>Second Item</li>
    <li>Third Item</li>
</ol>
```

### Output

```text
1. First Item
2. Second Item
3. Third Item
```

---

## The `<li>` Element

The `<li>` element defines a list item.

```html
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Each item in the list is represented by its own `<li>` element.

---

## Why Use an Ordered List?

Ordered lists are useful when the order of items is important.

Examples include:

- Recipes
- Instructions
- Rankings
- Tutorials
- Checklists

---

## Numbering Types

The `type` attribute changes the numbering style.

### Numbers (Default)

```html
<ol type="1">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
1. HTML
2. CSS
3. JavaScript
```

---

### Uppercase Letters

```html
<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
A. HTML
B. CSS
C. JavaScript
```

---

### Lowercase Letters

```html
<ol type="a">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
a. HTML
b. CSS
c. JavaScript
```

---

### Uppercase Roman Numerals

```html
<ol type="I">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
I. HTML
II. CSS
III. JavaScript
```

---

### Lowercase Roman Numerals

```html
<ol type="i">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
i. HTML
ii. CSS
iii. JavaScript
```

---

## Starting Number

The `start` attribute changes the starting value.

```html
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

Output:

```text
5. HTML
6. CSS
7. JavaScript
```

---

## Reversed Lists

The `reversed` attribute counts backward.

```html
<ol reversed>
    <li>Third Place</li>
    <li>Second Place</li>
    <li>First Place</li>
</ol>
```

Output:

```text
3. Third Place
2. Second Place
1. First Place
```

---

## Nested Ordered Lists

Lists can be nested inside other lists.

```html
<ol>
    <li>Frontend
        <ol>
            <li>HTML</li>
            <li>CSS</li>
        </ol>
    </li>

    <li>Backend
        <ol>
            <li>Python</li>
            <li>PHP</li>
        </ol>
    </li>
</ol>
```

### Output

```text
1. Frontend
   1. HTML
   2. CSS

2. Backend
   1. Python
   2. PHP
```

---

## Step-by-Step Example

```html
<ol>
    <li>Open a text editor.</li>
    <li>Create a new HTML file.</li>
    <li>Save the file with an .html extension.</li>
    <li>Open the file in a web browser.</li>
</ol>
```

This is a common use case for ordered lists because the steps should be completed in sequence.

---

## Common Uses

Ordered lists are commonly used for:

- Instructions
- Recipes
- Rankings
- Tutorials
- Procedures
- Top-ten lists

---

## Best Practices

- Use ordered lists when sequence matters.
- Keep list items concise and easy to read.
- Use nested lists only when necessary.
- Choose an appropriate numbering style for the content.
- Avoid using ordered lists when item order is unimportant.

---

## Notes

- The `<ol>` element creates an ordered list.
- The `<li>` element represents a list item.
- Ordered lists automatically number items.
- Numbering styles can be customized using the `type` attribute.
- Lists may be nested inside other lists.

---

## Related Articles

- [[HTML Unordered Lists]]
- [[HTML Description Lists]]
- [[HTML Tags & Elements]]
- [[HTML Block-Level vs Inline Elements]]