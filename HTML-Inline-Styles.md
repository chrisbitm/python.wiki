In HTML, inline styles are CSS rules applied directly to a specific HTML element using the style attribute inside that element’s opening tag.

They affect only that element and override styles from internal (<style>) or external (.css) stylesheets, unless overridden by !important.

```HTML
<h1 style="color:blue">Notice</h1>
<p style="color:red">Warning</p>
```
Inline Styles are for the most part discouraged because they are page specific and when you want to make major edits in the future it can become cumbersome when looking over an entire HTML Document.  This could also prove difficult when creating additional web pages if consistency among elements is your aim.

