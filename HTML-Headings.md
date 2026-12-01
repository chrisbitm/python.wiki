# HTML Headings

HTML headings define the structure and organization of a web page. There are six heading levels, ranging from `<h1>` to `<h6>`.

Headings help organize content into sections and establish a logical hierarchy for both users and assistive technologies.

## Heading Levels

```html
<h1>This is Heading 1</h1>
<h2>This is Heading 2</h2>
<h3>This is Heading 3</h3>
<h4>This is Heading 4</h4>
<h5>This is Heading 5</h5>
<h6>This is Heading 6</h6>
```

### Output

# This is Heading 1
## This is Heading 2
### This is Heading 3
#### This is Heading 4
##### This is Heading 5
###### This is Heading 6

---

## Heading Hierarchy

Headings should be used in a logical order to create a clear document structure.

Example:

```html
<h1>My Website</h1>

<h2>About Me</h2>
<p>Information about me.</p>

<h2>Projects</h2>

<h3>Web Development</h3>
<p>Project details.</p>

<h3>Programming</h3>
<p>Project details.</p>

<h2>Contact</h2>
<p>Contact information.</p>
```

Hierarchy:

```text
My Website
├─ About Me
├─ Projects
│  ├─ Web Development
│  └─ Programming
└─ Contact
```

---

## Best Practices

- Use only one `<h1>` element to represent the main topic of the page.
- Follow heading levels in order whenever possible.
- Do not skip heading levels solely for visual appearance.
- Use CSS for styling rather than choosing headings based on size alone.

---

## Accessibility and SEO

Headings are important for accessibility and search engine optimization (SEO).

- Screen readers use headings to help users navigate a page.
- Search engines use headings to better understand page structure and content.
- Proper heading hierarchy improves readability and organization.

---

## Notes

- `<h1>` represents the highest-level heading.
- `<h6>` represents the lowest-level heading.
- Headings provide structure, not just visual styling.
- Headings can contain text, links, and other inline elements.

---

## Related Articles

- [[Tags & Elements]]
- [[Simple HTML Document]]
- [[Paragraphs and Preformatted Text]]
