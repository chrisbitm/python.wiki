# HTML Address Element

The `<address>` element represents contact information for a person, organization, article, or website.

It is commonly used to provide information such as:

- Mailing addresses
- Email addresses
- Telephone numbers
- Website URLs
- Author information

---

## Basic Syntax

```html
<address>
    123 Main Street<br>
    Cleveland, OH 44101
</address>
```

### Output

123 Main Street  
Cleveland, OH 44101

---

## Contact Information

The `<address>` element can contain contact details for a person or organization.

```html
<address>
    Example Corporation<br>
    123 Main Street<br>
    Cleveland, OH 44101
</address>
```

---

## Email Addresses

The `<address>` element is commonly used with anchor elements to create clickable email links.

```html
<address>
    Email:
    <a href="mailto:support@example.com">
        support@example.com
    </a>
</address>
```

---

## Telephone Numbers

Telephone numbers can also be included.

```html
<address>
    Phone:
    <a href="tel:+12165551234">
        (216) 555-1234
    </a>
</address>
```

Mobile devices may allow users to call the number directly.

---

## Website Information

The `<address>` element can contain links to websites and contact resources.

```html
<address>
    Website:
    <a href="https://example.com">
        example.com
    </a>
</address>
```

---

## Article Author Information

The `<address>` element can be used to identify the author or maintainer of an article.

```html
<article>
    <h1>HTML Basics</h1>

    <p>Article content...</p>

    <address>
        Written by John Smith
    </address>
</article>
```

In this example, the `<address>` element provides information about the article's author.

---

## Combining Contact Methods

Multiple contact methods can be grouped together.

```html
<address>
    Example Corporation<br>
    123 Main Street<br>
    Cleveland, OH 44101<br><br>

    Email:
    <a href="mailto:support@example.com">
        support@example.com
    </a><br>

    Phone:
    <a href="tel:+12165551234">
        (216) 555-1234
    </a>
</address>
```

---

## Best Practices

- Use the `<address>` element for contact information only.
- Include meaningful contact details.
- Use anchor elements for email addresses and telephone numbers.
- Place the `<address>` element near the content it describes.

---

## Notes

- The `<address>` element is a semantic HTML element.
- Browsers typically display `<address>` content in italics by default.
- The `<address>` element can describe a person, organization, website, or article author.
- Contact information may include physical addresses, email addresses, telephone numbers, and website links.

---

## Related Articles

- [[HTML Semantic Elements]]
- [[HTML Anchors]]
- [[HTML Formatting]]
- [[HTML Block-Level vs Inline Elements]]