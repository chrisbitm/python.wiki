In addition, with the Paragraph Element, you can also Bold, Italic, and Underline Text, among other things.

### `<b>` and `<strong>`
Both will give the block of text a Visual Style.  On the surface, they look identical when viewed in a Web Browser; however, the `<strong>` element gives text a sense of importance.  The difference between these two is semantic meaning.  The `<b>` tag is used if you want to offset text from others in a styled manner, while the `<strong>` tag can be used by Screen Readers and Search Engines to emphasize importance of either a word or a phrase.
```HTML
<p><b>This is bold text</b></p>
<p><strong>Warning: </strong>This action cannot be undone</p>
```

### `<i>` and `<em>`
Same as with Bold.  `<i>` and `<em>` emphasize text with visual style.  They however differ.  `<i>` is used for style and presentation.  This can be Forign Words, Technical Terms, Speech Bubbles, etc.  While `<em>` is used to denote sematic weight of a word or phrase.  Screen Readers will render the text with emphasis as well.

```HTML
<p><i>This is italic text</i></p>
<p>This belongs to <em>Her</em>!  NOT <em>Him</em>!</p>
```

### `<mark>`
This will highlight text, as if using a Highlighter to a piece of paper.  This is more meaning than just giving text a yellow background.  It has more meaning than that.  It shows that what someone is viewing is important.  This can also be used to emphasize a result when using a search engine.

```HTML
<p>You searched for the word: <mark>Tomato</mark>.</p>
```

### `<del>` vs `<s>` vs `<ins>`
`<del>` marks content that has been removed from a Document with semantic intent.  It’s not just “crossed-out text” — it tells browsers, assistive tech, and search engines: This text used to be here, but it has been deleted.  Screen Readers may be able to tell you that it is deleted text, which enhances accessibility.

Uses of the `<del>` element is for legal documentation, revision provisioning, CMS Systems, etc.  This Element is used to tell the Viewer that Text "used to be here, but it isn't anymore.  It is also commonly paired with the Insert Element.

```HTML
<p>This Policy is <del>Terminated</del>!</p>
```

`<s>` means “This is no longer accurate or relevant,” rather than text that was removed.  An example of this is a Grocery Website when a Price Tag is Slashed denoting either a Lower Price or a Sale

```HTML
<p>Sale:<br /> <s>$3.99</s> $2.34</p>
```

`<ins>` is the opposite of the Delete Element.  It is used to tell Web Browsers that "This reading has been updated and/or reworked."  As mentioned above, this is commonly used with the `<del>` tag.
```HTML
<p>This Policy is <del>Terminated</del> <ins>Updated</ins>!</p>
```

### `<sub>` and `<sup>`
The Subscript Element renders text in a smaller font half a line below the normal flow of text.  This is useful if you want to display things such as chemical formulas.

```HTML
<p>H<sub>2</sub>O</p>
```

The Superscript Element renders text in a smaller font but half a line above the normal flow of text.  This is useful if you want to display things such as Mathematical Equations.  It can also be used to denote Footnote Citations

```HTML
<p>2<sup>3</sup> equals 8</p>
<p><sup>[1]</sup>William Shakespeare - Romeo & Juliet</p>
```