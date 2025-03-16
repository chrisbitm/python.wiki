The basic structure of an HTML document (Or HTML Skeleton), provides a foundation for creating web pages. It consists of several essential elements that establish the structure and define the content of the page.

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Page Title</title>
    <style>
        <!-- Styles go here -->
    </style>
</head>
<body>
    <!-- Content goes here -->
<script>
    <!-- JavaScript goes here -->
</script>
</body>
</html>
```
* `<!DOCTYPE html>` declares the document as HTML5.
* `<html>` is the root element that contains all other HTML elements.
* `<head>` contains metadata like the page title, character encoding, and links to stylesheets or scripts.
* `<title>`specifies the title of the web page (appears on the browser tab).
* `<body>` is where all visible content and elements of the page are placed.
<br />
If using a different HTML version, replace the line starting with <!DOCTYPE html> at the very top of the page. <br />
<br />
Metadata tags provide information about the web page and are essential for search engines and other web services. For example, the lang attribute specifies the language of the rendered elements. <br />
<br />
It is best practice to place styles at the top of the document. Web browsers render an HTML document progressively as it loads, meaning that styles at the top are applied immediately, preventing any unstyled content from being displayed. Additionally, inline styles fall under Cascading Style Sheets (CSS), which are treated as "render-blocking" by web browsers. Placing styles near the top ensures they are loaded and applied before the page's content is displayed. <br />
<br />
Similarly, scripts should be placed at the bottom of the document. If a script is at the top, the browser must load and execute it before continuing to parse and render the rest of the document. To provide a better user experience, placing scripts at the bottom ensures that content and styles are displayed first, minimizing loading delays.