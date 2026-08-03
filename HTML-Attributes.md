All HTML Elements can contain Attributes.  They provide additional information about an Element and help control its behavior or appearance. They're always included in the opening tag of an element and typically consist of a name-value pair. Here are some common Attributes:

## `href` 
`href` stands for HyperText Reference.  It specifies the URL a Hyperlink should navigate to.
```HTML
<a href="https://website.com/">Click to view Website</a>
```

## `src`
`src` stands for Source.  It Defines the location of an Image File.  This can either be an Absolute or Relative Path.
```HTML
<img src="Mountains.png" />
```

## `alt`
Provides alternative text if the image cannot be displayed.  This is a recommended attribute.
```HTML
<img src="Mountains.png" alt="Some Landscapes" />
```

## `class` & `id`
Used to apply CSS styles or JavaScript functionality to specific elements.
```HTML
<p class="section">This element will have a different style than the rest!</p>
```
```HTML
<p id="section">This element will have a different style than the rest!</p>
```


## `style`
Allows for inline CSS styling.  It is not recommended because it will cause the page to render more slowly.
```HTML
<p style="text-transform:uppercase;">This will become Uppercase Text</p>
```
## `title`
Adds a tooltip when hovered over an element.
- **`disabled`**, **`readonly`** (for form elements): Controls user interaction with input fields.
- **`target`** (for `<a>`): Specifies where to open a linked document (e.g., `_blank` for a new tab).
- **`data-*`**: Custom attributes for storing extra information, often used in JavaScript.