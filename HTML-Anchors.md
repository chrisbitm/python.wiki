Anchor Tags, represented by the `<a>` Tag, are used to create Hyperlinks in a Webpage. They allow Users to navigate to other pages, websites, or even specific Sections within a Page.

```HTML
<a href="#">Click Here</a>
```
* If you are a Developer and creating a Website.  You can use `#` as a Placeholder in order to test to see how the Document will look.  Since there is no URL specified, the Anchor will not redirect.

### Example 2
```HTML
<a href="https://www.youtube.com/">Visit YouTube</a>
```
* `href` stands for Hypertext Reference.  It is an Attribute use to create a Hyperlink to either a different portion of the same Page, different Website, or a different Page on the same website.
* `http://www.youtube.com/` is the website that you will go to when clicking on `Visit YouTube`.

### Example 3
```HTML
<a href="www.youtube.com/" 
 target="_blank" 
 rel="noopener noreferrer" 
 title="This will bring you to the YouTube Website">
 Visit YouTube
</a>
```
* `target="_blank"` opens the Page in a new Tab at the Top of your Browser.  If a `target` is not specified, the link will open in the same tab.  This is the same as saying `target="_self"`
* The `title` attribute displays the text whenever the User hovers over the Hyperlink with their Mouse.  This is also called a Tooltip.
* The `rel` attribute defines the relationship between the current page and the linked resource.  More on this below.  It is especially useful for improving SEO, Security, and Accessibility.

### `rel="nofollow"`
You are telling Search Engines not to pass any Link Equity (OR Rank) to the Linked Page. This is useful to preventing spam links in user-generated content.
In other words, from the example YouTube above, the site doesn't become more popular based on the traffic of your site.
```HTML
<a href="https://example.com" rel="nofollow">Visit Example</a>
```

### `rel="noopener"`
This is a Security Feature that helps protect your Website from potential vulnerabilities. When you use this attribute, it prevents the newly opened tab from being able to access the window.opener property. This reduces the risk of the newly opened tab potentially manipulating the original page with malicious scripts.

### `rel=noreferrer`
This is a Privacy Attribute that prevents the Referrer header from being sent.  Or, in other words, your site.  Following the example below.  If you have an external link to YouTube on your site, then the YouTube Domain will not know :
```HTML
<a href="http://www.youtube.com/" rel="noreferrer">Click to go to YouTube</a>
```
