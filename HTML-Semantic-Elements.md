# HTML Semantic Elements

Semantic elements are HTML elements that describe the meaning and purpose of their content.

Unlike generic elements such as `<div>` and `<span>`, semantic elements provide information about the role of content within a document.

Semantic HTML improves:

- Readability
- Accessibility
- Search engine optimization (SEO)
- Document structure

---

## What Are Semantic Elements?

Semantic elements clearly describe their purpose.

Example:

```html
<header>
    Website Header
</header>
```

The browser, search engines, and assistive technologies can understand that the content represents a page header.

---

## Non-Semantic vs Semantic Elements

### Non-Semantic Elements

```html
<div>
    Navigation Links
</div>
```

The purpose of the content is not obvious.

---

### Semantic Elements

```html
<nav>
    Navigation Links
</nav>
```

The purpose of the content is immediately clear.

---

## Common Semantic Elements

| Element | Purpose |
|----------|----------|
| `<header>` | Introductory content or page header. |
| `<nav>` | Navigation links. |
| `<main>` | Main content of a document. |
| `<section>` | Related content grouped together. |
| `<article>` | Independent content. |
| `<aside>` | Supplementary content. |
| `<footer>` | Footer information. |

---

## The `<header>` Element

The `<header>` element represents introductory content.

```html
<header>
    <h1>My Website</h1>
</header>
```

Common uses include:

- Site titles
- Logos
- Introductory text
- Navigation containers

---

## The `<nav>` Element

The `<nav>` element contains navigation links.

```html
<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
</nav>
```

Navigation menus are commonly placed within this element.

---

## The `<main>` Element

The `<main>` element contains the primary content of a page.

```html
<main>
    <h2>Latest News</h2>

    <p>Article content...</p>
</main>
```

A document should generally contain only one `<main>` element.

---

## The `<section>` Element

The `<section>` element groups related content.

```html
<section>
    <h2>Products</h2>

    <p>Product information...</p>
</section>
```

Sections typically include a heading.

---

## The `<article>` Element

The `<article>` element represents self-contained content.

```html
<article>
    <h2>HTML Tutorial</h2>

    <p>Tutorial content...</p>
</article>
```

Examples include:

- Blog posts
- News articles
- Forum posts
- Product reviews

---

## The `<aside>` Element

The `<aside>` element contains content related to the main content.

```html
<aside>
    Related Articles
</aside>
```

Common uses include:

- Sidebars
- Advertisements
- Related links
- Supplementary information

---

## The `<footer>` Element

The `<footer>` element contains footer information.

```html
<footer>
    Copyright 2026 Example Company
</footer>
```

Common uses include:

- Copyright notices
- Contact information
- Privacy policies
- Terms of service

---

## Semantic Layout Example

```html
<header>
    Website Header
</header>

<nav>
    Navigation Links
</nav>

<main>
    <section>
        <article>
            Content
        </article>
    </section>

    <aside>
        Sidebar
    </aside>
</main>

<footer>
    Footer Information
</footer>
```

### Structure

```text
Header

Navigation

Main
├─ Section
│   └─ Article
└─ Aside

Footer
```

---

## Semantic Elements vs DIV Elements

### DIV Layout

```html
<div id="header">
    Header
</div>

<div id="navigation">
    Navigation
</div>
```

The purpose of each section must be inferred from the ID.

---

### Semantic Layout

```html
<header>
    Header
</header>

<nav>
    Navigation
</nav>
```

The purpose is immediately understood.

---

## Benefits of Semantic Elements

Semantic elements provide:

- Improved accessibility
- Better document structure
- Easier maintenance
- Improved SEO
- Better readability for developers

---

## Best Practices

- Use semantic elements whenever an appropriate one exists.
- Reserve `<div>` for situations where no semantic element fits.
- Keep content organized and meaningful.
- Use headings within sections when appropriate.
- Maintain a logical document structure.

---

## Notes

- Semantic elements describe the purpose of content.
- They improve accessibility and document structure.
- Modern websites commonly use semantic elements instead of large numbers of `<div>` elements.
- Semantic elements help browsers, search engines, and assistive technologies understand content.

---

## Related Articles

- [[HTML Layout]]
- [[HTML DIV Elements]]
- [[HTML Element Hierarchy]]
- [[HTML Block-Level vs Inline Elements]]
- [[HTML Document Object Model (DOM)]]
