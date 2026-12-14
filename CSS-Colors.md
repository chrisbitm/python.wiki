# HTML Colors

Colors can be applied to HTML elements using the `style` attribute.

```html
<p style="color: red;">Red Text</p>
```

---

## Color Names

HTML supports predefined color names.

```html
<p style="color: red;">Red Text</p>
<p style="color: blue;">Blue Text</p>
<p style="color: green;">Green Text</p>
```

Common color names include:

| Color |
|---------|
| `red` |
| `green` |
| `blue` |
| `black` |
| `white` |
| `yellow` |
| `purple` |
| `orange` |

---

## HEX Colors

HEX colors begin with the `#` symbol followed by six hexadecimal characters.

```html
<p style="color: #ff0000;">
    Red Text
</p>
```

### Common Examples

| Color | HEX |
|---------|---------|
| Red | `#ff0000` |
| Green | `#00ff00` |
| Blue | `#0000ff` |
| White | `#ffffff` |
| Black | `#000000` |

---

## RGB Colors

RGB stands for **Red, Green, Blue**.

Each value ranges from `0` to `255`.

```html
<p style="color: rgb(255, 0, 0);">
    Red Text
</p>
```

### Examples

| Color | RGB |
|---------|---------|
| Red | `rgb(255, 0, 0)` |
| Green | `rgb(0, 255, 0)` |
| Blue | `rgb(0, 0, 255)` |

---

## RGBA Colors

RGBA adds an alpha channel for transparency.

The alpha value ranges from:

```text
0.0 (fully transparent)
1.0 (fully opaque)
```

Example:

```html
<p style="color: rgba(255, 0, 0, 0.5);">
    Semi-transparent Red Text
</p>
```

---

## HSL Colors

HSL stands for:

- Hue
- Saturation
- Lightness

Example:

```html
<p style="color: hsl(0, 100%, 50%);">
    Red Text
</p>
```

### Components

| Component | Meaning |
|------------|------------|
| Hue | Color on the color wheel |
| Saturation | Color intensity |
| Lightness | Brightness of the color |

---

## HSLA Colors

HSLA adds transparency to HSL.

Example:

```html
<p style="color: hsla(0, 100%, 50%, 0.5);">
    Semi-transparent Red Text
</p>
```

---

## Text Colors

Text color is controlled using the `color` property.

```html
<p style="color: blue;">
    Blue Text
</p>
```

---

## Background Colors

Background color is controlled using the `background-color` property.

```html
<p style="background-color: yellow;">
    Highlighted Text
</p>
```

---

## Best Practices

- Use colors that provide sufficient contrast.
- Avoid relying solely on color to convey meaning.
- Choose colors that improve readability.
- Maintain consistency throughout a website.

---

## Notes

- Colors are commonly applied using CSS.
- Color values can be specified using names, HEX, RGB, RGBA, HSL, and HSLA.
- Modern websites often define colors in external stylesheets.

---

## Related Articles

- [[Inline Styles]]
