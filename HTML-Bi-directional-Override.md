# HTML Bi-Directional Override

The `<bdo>` (Bi-Directional Override) element overrides the current text direction and forces text to be displayed in a specified direction.

It is primarily used when working with languages that are written from right to left (RTL), such as Arabic and Hebrew, or when displaying mixed-language content.

---

## Basic Syntax

The `<bdo>` element requires the `dir` attribute.

```html
<bdo dir="rtl">
    Hello World
</bdo>
```

### Output

```text
dlroW olleH
```

The text is displayed from right to left because the direction has been explicitly overridden.

---

## The dir Attribute

The `dir` attribute specifies the text direction.

### Left-to-Right (LTR)

```html
<bdo dir="ltr">
    Hello World
</bdo>
```

Most English-language documents use left-to-right text direction.

---

### Right-to-Left (RTL)

```html
<bdo dir="rtl">
    Hello World
</bdo>
```

The text is rendered from right to left.

---

## Why Use `<bdo>`?

Most web pages automatically determine text direction based on the language being used.

The `<bdo>` element is intended for situations where the default direction must be overridden.

Examples include:

- Multilingual websites
- Language-learning materials
- Demonstrations and tutorials
- Specialized formatting requirements

---

## Mixed Content Example

```html
<p>
    English Text:
    <bdo dir="rtl">
        Hello World
    </bdo>
</p>
```

This forces the enclosed text to be displayed in the reverse direction.

---

## BDO vs Language Settings

The `lang` attribute identifies the language of content:

```html
<p lang="ar">
    مرحبا بالعالم
</p>
```

The `<bdo>` element controls how the text direction is displayed:

```html
<bdo dir="rtl">
    Hello World
</bdo>
```

These serve different purposes and may be used together when appropriate.

---

## Best Practices

- Use `<bdo>` only when text direction must be explicitly overridden.
- Prefer normal language settings whenever possible.
- Use the `lang` attribute to identify language.
- Use `<bdo>` sparingly, as forced direction changes may confuse readers.

---

## Notes

- The `<bdo>` element is a semantic text element.
- The `dir` attribute is required.
- Common values include `ltr` and `rtl`.
- Most HTML documents do not require the use of `<bdo>`.
- The element is most commonly encountered on multilingual websites.

---

## Related Articles

- [[HTML Language Attribute]]
- [[HTML Semantic Elements]]
- [[HTML Attributes]]
