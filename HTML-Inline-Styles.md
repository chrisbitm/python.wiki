In HTML, inline styles are CSS rules applied directly to a specific HTML element using the style attribute inside that element’s opening tag.

They affect only that element and override styles from internal (<style>) or external (.css) stylesheets, unless overridden by !important.

The Syntax for this is
```
<tag style="property:value">
```

```HTML
<h1 style="color:blue">Notice</h1>
<p style="color:red">Warning</p>
```
Inline Styles are for the most part discouraged because they are page specific and when you want to make major edits in the future it can become cumbersome when looking over an entire HTML Document.  This could also prove difficult when creating additional web pages if consistency among elements is your aim.

In-line Styles are Cascading Style Sheet (CSS) Properties and are written in much the same way.  However, you have to declare the `style=` Attribute to whatever Element

There are a few use cases as to why using Inline Styles are relevant.  For starters, if you don't want consistency for a Page or Two on your Website then 