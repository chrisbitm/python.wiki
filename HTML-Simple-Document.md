HTML are Text Documents.  They are the structure for Web Pages.  Below is a simple HTML Document and is used as a simple Template.

For Windows Users, you can use Notepad.  For Mac Users, you can use TextEdit.  For Linux, you can use Nano.



Most HTML elements follow the below syntax.  A Start Tag, denoted by open Ankle Brackets `<>`; and a Closing tag, which is the Forward Slash Character `/` followed by the same Tag Name. 

```
<tag name>Content goes here</tag name>
```

You can use other Text Editors such as Notepad++ or VS Code as well if you prefer to have better formatting when coding the Documents.  Below, you will see indentation in the code that various Text Editor Programs may employ for better readability but is not necessary to do so.  It is however, best practice.

```HTML
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <h1>My First Heading</h1>
    <p>My first paragraph.</p>
</body>
</html>
```
* The `<!DOCTYPE html>` tag is a declaration that tells the Web Browser that this is an HTML 5 Document.  It is imperative that this goes at the very top of the Page.
* The `<html>` tag is the root element of an HTML page.  Everything must go within this tag.
* The `<head>` tag contains Meta Information about the HTML Page.  A common element is `title`.
* The `<title>` tag specifies a Title for the HTML Page (Which is shown in the Web Browser's Page Tab).
* The `<body>` tag defines the Document's Body, and is a Container for all the visible Content, such as Headings, Paragraphs, Images, et cetera.  Everything that is within `<body>` `</body>` is displayed on the Web Page to the Viewer.
* The `<h1>` tag defines a Heading.
* The `<p>` tag defines a Paragraph of Text.

When you have typed the above into a Text Editor, save it as an HTML Document and open the Document in a Web Browser to see the results.

As you may already know, a Web Browser is used for reading HTML Documents.  The Web Browser never display Tags.  However, they are used to determine how to display the content.

There are some HTML Elements that can render correctly without an End Tag; however, it is not wise to do so because unexpected results may occur than intended.