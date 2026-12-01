# HTML Setting the Language

The `lang` attribute specifies the language of an HTML document or element. Setting the correct language improves accessibility, helps screen readers pronounce words correctly, and can assist search engines in understanding the content.

## Document Language

The document language is typically defined in the opening `<html>` tag.

```html
<html lang="en-US">
```

### Language Codes

The first part identifies the language, while the second part identifies the region.

| Code | Description |
|--------|--------|
| `en-US` | English (United States) |
| `en-GB` | English (United Kingdom) |
| `es-ES` | Spanish (Spain) |
| `de-DE` | German (Germany) |
| `fr-FR` | French (France) |

---

## Element Language

The `lang` attribute can also be applied to individual elements when content appears in a different language.

```html
<h3>Greetings and Goodbyes</h3>

<p>English Greeting: Hello</p>
<p lang="de">Hallo</p>

<p>English Goodbye: Farewell</p>
<p lang="de">Lebewohl</p>
```

This allows user agents such as screen readers to correctly interpret and pronounce content written in another language.

---

## Best Practices

- Set the document language in the `<html>` element.
- Apply `lang` to individual elements when content is written in a different language.
- Use language codes that accurately represent the content.

---

## Notes

- The `lang` attribute improves accessibility.
- Screen readers use the language information to improve pronunciation.
- Search engines may use the language setting when indexing content.

---

## Related Articles

- [[Simple HTML Document]]
- [[Advanced Skeleton]]
- [[Attributes]]