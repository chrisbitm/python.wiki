In HTML, Comments are notes or explanations in the code that are ignored by the browser and not displayed on the Webpage.  It is helpful to the developer as well as others when working on websites to determine what a block of code does.

You can have comments that span one or multiple lines.

```HTML
<!-- This is a comment -->
```
* `<!--` This syntax marks the beginning of the Comment
* `-->` signifies the end of the Comment.

```HTML
<!--
  This is a Multi-Line Comment
  Here you can discuss a Block 
  of code or anything you want.
-->
```

You can even use it to temporarily disable code so that it will not render in a Browser.  This is useful if you want to debug a Webpage.
```HTML
<!--
<p>My name is Jacob and I am 10 years old.</p>
<img src="jacob.jpg" alt="School Picture" Height="100px" />
-->

<img src="lamp.jpg" alt="A functioning lamp" height="50px" />
```
* The Broswer will not render the Paragraph Element nor the Image Element because it's been commented out.  To display this, just remove the `<!-- -->`

Comments can be also used to organize code to improve readability and organization.  The more Comments you have could prove to be for the better and can help any developer (Including you) with Website Development.