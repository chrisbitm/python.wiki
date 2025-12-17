Setting the language in HTML specifies the natural language of the Content.  It is essential for accessibility, screen readers, search engines, translation tools, and browser behavior.

There are two ways that this can be done with the `lang` Attribute.  Either on a Document Level or Element Level.
```HTML
<html lang="en-US">
```
* This is known as a Country Code.  The first two signifies the Language.  The remaining two define the Country.

The above tells Search Engines and Screen Readers that the HTML Document is in English Speaking territories of the United States.  It is declared inside the `HTML` tag at the very top of the Document after the `!doctype`.  If a different language is preferred, you can use `html lang="es" for Spanish Speaking territories or `html lang="de" for German Speaking territories and vice versa.

Screen Readers will have a better chance to pronounce words correctly, knowing best how to enunciate a word with proper hyphenation and Punctuation marks.  It just helps for a more accurate translation.

It also helps with Search Engines.

You can also set an element to a different language.  For instance:
```HTML
<h3>Greetings and Goodbyes</h3>
<p>English Greeting: Hello</p>
<p lang="de">Hallo</p>
<hr />
<p>English Goodbye: Farewell</p>
<p lang="de">Lebewohl</p>
```
* It is best to declare an element in the language of the content for User Agents such as Screen Readers to best know how to handle its Content.

It is best to declare the Language of your Document at the beginning of an HTML File so it can be indexed properly for better Search Engine Optimization among other things.