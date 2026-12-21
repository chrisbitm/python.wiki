# HTML Layout

HTML layout refers to the structural organization of content on a web page.

HTML provides the framework of a page using elements that define sections, containers, and content areas.

Modern websites commonly use semantic elements to create page layouts.

---

## Basic Page Structure

A typical web page may contain:

```html
<header>
    Header
</header>

<nav>
    Navigation
</nav>

<main>
    Main Content
</main>

<footer>
    Footer
</footer>
```

Each element represents a specific section of the page.

---

## Common Layout Elements

| Element | Purpose |
|----------|----------|
| `<header>` | Introductory content or site header. |
| `<nav>` | Navigation links. |
| `<main>` | Main page content. |
| `<section>` | Related content grouped together. |
| `<article>` | Independent content. |
| `<aside>` | Supplementary content. |
| `<footer>` | Footer information. |
| `<div>` | Generic container element. |

---

## Example Layout

```html
<header>
    Header
</header>

<nav>
    Navigation
</nav>

<main>
    <section>
        Main Content
    </section>

    <aside>
        Sidebar
    </aside>
</main>

<footer>
    Footer
</footer>
```

### Layout Structure

```text
Header

Navigation

Main Content
├─ Section
└─ Sidebar

Footer
```

---

## Using DIV Elements

The `<div>` element can be used to organize sections of content.

```html
<div class="header">
    Header
</div>

<div class="content">
    Main Content
</div>
```

Historically, layouts were commonly built using `<div>` elements.

---

## Semantic Layouts

Modern websites often prefer semantic elements.

```html
<header>
</header>

<nav>
</nav>

<main>
</main>

<footer>
</footer>
```

These elements provide meaning and improve accessibility.

---

## Common Layout Patterns

### Single Column

```text
Header

Content

Footer
```

---

### Two Column

```text
Header

Sidebar | Content

Footer
```

---

### Three Column

```text
Header

Sidebar | Content | Sidebar

Footer
```

---

## Best Practices

- Use semantic elements whenever possible.
- Structure content logically.
- Keep layouts simple and organized.
- Use CSS to control positioning and appearance.
- Avoid using tables for page layout.

---

## Notes

- HTML defines the structure of a page.
- Layout elements organize content into meaningful sections.
- CSS controls how layout elements are displayed.
- Modern websites commonly use semantic HTML elements.

---

## Related Articles

- [[HTML Semantic Elements]]
- [[HTML DIV Elements]]
- [[HTML Element Hierarchy]]
- [[HTML Advanced Skeleton]]
