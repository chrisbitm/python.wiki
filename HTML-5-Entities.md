# HTML Entities

HTML entities are special codes used to display reserved characters, symbols, and characters that may not be easily typed on a keyboard.

Entities begin with an ampersand (`&`) and end with a semicolon (`;`).

---

## Why Are HTML Entities Needed?

Some characters have special meaning in HTML.

For example:

```html
<p>This is a paragraph.</p>
```

The browser interprets:

```html
<p>
```

as an HTML tag.

To display the less-than symbol (`<`) as text, an HTML entity must be used.

```html
&lt;
```

Output:

```text
<
```

---

## Basic Syntax

```html
&entity_name;
```

Example:

```html
&lt;
```

Output:

```text
<
```

---

## Common HTML Entities

| Character | Entity |
|------------|------------|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&apos;` |

---

## Less-Than Symbol

### HTML

```html
&lt;
```

### Output

```text
<
```

---

## Greater-Than Symbol

### HTML

```html
&gt;
```

### Output

```text
>
```

---

## Ampersand

### HTML

```html
&amp;
```

### Output

```text
&
```

---

## Quotation Marks

### HTML

```html
&quot;
```

### Output

```text
"
```

---

## Apostrophes

### HTML

```html
&apos;
```

### Output

```text
'
```

---

## Displaying HTML Code

Entities are commonly used when displaying HTML code examples.

### HTML

```html
&lt;h1&gt;Hello World&lt;/h1&gt;
```

### Output

```html
<h1>Hello World</h1>
```

Without entities, the browser would interpret the tags instead of displaying them.

---

## Non-Breaking Space

The `&nbsp;` entity creates a non-breaking space.

### HTML

```html
Hello&nbsp;World
```

### Output

```text
Hello World
```

Unlike a normal space, the browser will attempt to keep both words together on the same line.

---

## Multiple Spaces

Browsers normally collapse multiple spaces into a single space.

### HTML

```html
Hello     World
```

### Output

```text
Hello World
```

Using entities:

```html
Hello&nbsp;&nbsp;&nbsp;&nbsp;World
```

### Output

```text
Hello    World
```

---

## Currency Symbols

HTML entities can represent currency symbols.

| Symbol | Entity |
|----------|----------|
| $ | `&#36;` |
| ¢ | `&cent;` |
| £ | `&pound;` |
| ¥ | `&yen;` |
| € | `&euro;` |

### Example

```html
&pound;49.99
```

Output:

```text
£49.99
```

---

## Copyright Symbol

### HTML

```html
&copy;
```

### Output

```text
©
```

Commonly used in website footers.

---

## Registered Trademark Symbol

### HTML

```html
&reg;
```

### Output

```text
®
```

---

## Trademark Symbol

### HTML

```html
&trade;
```

### Output

```text
™
```

---

## Mathematical Symbols

| Symbol | Entity |
|----------|----------|
| ± | `&plusmn;` |
| × | `&times;` |
| ÷ | `&divide;` |
| ≠ | `&ne;` |
| ≤ | `&le;` |
| ≥ | `&ge;` |

### Example

```html
5 &lt; 10
```

Output:

```text
5 < 10
```

---

## Numeric Character References

Entities can also be written using numbers.

### Decimal

```html
&#169;
```

Output:

```text
©
```

### Hexadecimal

```html
&#xA9;
```

Output:

```text
©
```

Both produce the same result.

---

## Common Uses

HTML entities are commonly used for:

- Displaying HTML code examples
- Reserved HTML characters
- Special symbols
- Currency symbols
- Mathematical symbols
- Copyright notices
- Non-breaking spaces

---

## Best Practices

- Use entities when displaying reserved HTML characters.
- Use entities when special symbols are needed.
- Prefer named entities when available because they are easier to read.
- Use numeric references for symbols that do not have common names.
- Test special characters across different browsers and devices.

---

## Notes

- HTML entities begin with `&` and end with `;`.
- Entities allow special characters to be displayed correctly.
- Browsers interpret entities and display their corresponding characters.
- Reserved HTML characters should be represented using entities when displayed as text.

---

## Related Articles

- [[HTML Tags & Elements]]
- [[HTML Paragraphs and Preformatted Text]]
- [[HTML Computer Code]]
- [[HTML Attributes]]
- [[HTML Metadata]]