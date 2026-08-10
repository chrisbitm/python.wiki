The `<p>` element denotes a Block of text.  Using this Element will always start a new line and adds a bit of margin between text bodies.  
```HTML
<p>This is a Paragraph of text</p>
<p>This is another Paragraph of text</p>
```
If there are any spaces in between the tags, the Web Browser ignores it even if there is space in the beginning of the text.  The next two examples will render the same results.
```HTML
<p>
 This paragraph
contains a lot of lines
   but the browser
ignores it.
</p>

<p>
This paragraph
contains a lot                of lines
but the browser
ignores it.
</p>
```

None can be sure how the page will be displayed on screen.  You may be viewing the Web Page on a Desktop with a Big Monitor or a Laptop not hooked up to a second monitor or a Mobile Device with an even smaller Display Screen.  To make matters worse, resizing the Web Browser's Window Pane will also show different results as well.

One of the tricks that can be used to display text as proper as typed on the page. Such as viewing a poem, you can use the `pre` Element, stands for pre-formatted text.  The below example will not render the beginning of this poem as you may intend.
```HTML
<p>
   Roses are red.
   Violets are Blue.
</p>
```
However, using the `pre` Element will render the start of this poem correctly, even including the indentation before the start of each line.
```HTML
<pre>
   Roses are red.
   Violets are Blue.
</pre>
```
