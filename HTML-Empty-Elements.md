Empty elements are tags that don’t have any content between opening and closing tags. They are self-contained and don’t require a closing tag. Instead, they serve a specific structural or functional purpose.

Below are the most common Void (Empty) Elements:

# Common Elements
## `<br>`
This creates a simple Line Break between Text:
```html
<p>Roses are Red.<br>Violets are Blue.<br>You are very ugly.<br>
And yet I am falling even more in love with you.</p>
```

## `<hr>`
This inserts a Horizontal Line (Thematic Break) that acts as a Visual Separator between ambiguous content.
A real-world example of the `<hr>` tag is when you want to separate sections in an article, a blog post, or a webpage. Here’s an example of how you might use it:

```html
<h1>Welcome to My Blog</h1>
<p>Hello! I'm excited to share my thoughts with you.</p>
<hr>
<h2>Latest Post: Web Design Tips</h2>
<p>Want to make your website look professional? Here are a few tips...</p>
<hr>
<h2>Contact Me</h2>
<p>If you have any questions, feel free to reach out by contacting me <a href="#">here!</a></p>
```
* Horizontal Rules can make content easier to read and more organized. It's simple, effective, and widely used across various Websites.

## `<img>` (image)
This code allows you do display images on your Web Page.

You can either use Absolute Paths or Relative Paths.
```html
<img src="Mountain.jpg" alt="Snowy Caps" Height="100px" Width="300px">

<img src="Images/Beach_Photo" alt="Summer Bliss">
```
* `src` stands for Source.  This is the location of the file that you want to upload.
* `alt` stands for Alternative Text.  For instance, in the above example, if the Beach Photo had trouble loading, you can hover your mouse over the loading image and the text `Summer Bliss` will be displayed.
* `Height` and `Width` will tell the browser the dimensions on how to display the image.  If both are omitted, then the image will be displayed at its default size.  However, if either one or the other is omitted, for instance there is no `Width` but Height` attribute mentioned, then the image will be displayed at proportioned size. 


There are many others, but above are the common ones.

Additionally, you can use a trailing slash `/` on these and the browser will still render correctly like so
```html
<!--Line Break Trailing Slash-->
<p>I am a <br />
handsome person</p>

<!--Thematic Break Trailing Slash-->
<h1>Section 1</h1>
<p>This is a section</p>
<hr />

<h1>Section 2</h1>
<p>This is another section</p>
<hr />

<!--Notice the Trailing Slash at the end before "Greater Than" Bracket-->
<img src="Images/Beach_Photo" alt="Summer Bliss" height="100px" />

```