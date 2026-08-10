All HTML Elements can contain Attributes.  They provide additional information about an Element and help control its behavior and appearance. They're always included in the opening tag of an element and typically consist of a name-value pair. Here are some common Attributes:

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

## `height` & `width`
When it comes to Image Elements, If either a Height or a Width Attribute is present, the image itself will be full scale.  You can also have a custom height or width.  Careful, because specifying the wrong dimensions may distort the image to unfavorable results.
```HTML
<img src="Mountains.png" height="200px" width="50px" />
``` 
However, if you use the `auto` value, the dimensions will be proportional.
```HTML
<img src="Mountains.png" height="auto" width="50px" />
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

## `lang`
The Language Attibute goes at the top of the page in the `html` element.  This specifies the language of the Document and defines the language of its contents.

The First two characters define the language.  The last two characters define the Country.  Below is an example with the 
```HTML
<!doctype html>
<html lang="en-US">
<body>
<h1>My First Page</h1>
</body>
</html>
```

## `style`
Allows for inline CSS styling.  This can be used to change the background color of an element using `background-color`, changing the size of font or changing its type-face using `font-size` and `font-family`.  It is not recommended to use the Style Attribute because it will cause the page to render more slowly than usual.  Regardless, The syntax for Style is a Property-Value pair and its syntax is `<tagname style="property:value">...</tagname>` If you want to add more properties to an Element, use the Semi-colon to `;` in between different properties
```HTML
<p style="background-color:blue;color:white;font-size:20px;text-transform:uppercase;">This will become Uppercase Text</p>
```

## `title`
The Value of this Attribute shows a tooltip when hovered over its Element.
```HTML
<!doctype html>
<html lang="en-US">
<head>
<title>My First Page</title
</head>
<body>
<h1 title="Heading Title">Flowers</h1>
<p title="Description">This is a description about Flowers.</p>
</body>
</html>
```

You can use either single or double quotes when it comes to HTML Attributes.  They also aren't Case-Sensitive, However, it is recommended to use Double Quotes for Attributes and all lower-case for all elements.