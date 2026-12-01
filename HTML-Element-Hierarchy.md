# HTML Parent and Child Elements

HTML elements can be nested within other elements to create structure. When one element contains another, they form a parent-child relationship.

## Parent Element

A parent element contains one or more elements.

```html
<div>
    <p>Hello World</p>
</div>
```

In this example:

- `<div>` is the parent element.
- `<p>` is the child element.

---

## Child Element

A child element is an element contained directly within another element.

```html
<div>
    <p>Hello World</p>
</div>
```

The `<p>` element is a child of the `<div>` element.

---

## Nested Elements

Elements can contain multiple levels of nesting.

```html
<body>
    <section>
        <article>
            <p>Hello World</p>
        </article>
    </section>
</body>
```

Hierarchy:

```text
body
└── section
    └── article
        └── p
```

---

## Notes

- Parent elements can contain multiple child elements.
- A child element can also be the parent of another element.
- Empty (void) elements cannot contain child elements.

---

## Related Articles

- [[Tags & Elements]]
- [[Simple HTML Document]]
- [[Empty Elements (Void Elements)]]
- [[Advanced Skeleton]]