# Why no HTML parsing support?
- HTML's parsing is sloppy, which causes a few problems:
    - There are no errors in HTML — everything fails silently, and HTML will instead try to guess what you meant, which can make it very difficult to debug.
    - Special elements like `table`, `tr`, `td`, `th`, `select`, `option`, `picture`, `video`, etc. cannot be templated at all, because the parser will try to make "corrections" to the partially complete DOM.
- HTML is case-insensitive. This makes it impossible to express JS properties as attributes, for example.
- HTML is _slow_. According to my tests, I've seen about 1600-2500% parsing speed improvements from using XHTML instead. 
- XHTML, unlike HTML, supports self-closing tags, which is a significant ergonomics improvement when dealing with custom elements that very often don't have content and can have long names.

# What changes do I need to make to convert my HTML to XHTML?
- You need to close void elements like `<br>`, `<hr>`, `<input>`. They can of course be self-closing, like every element in XML can be. Example:
```html
<!-- XHTML, GOOD -->
<br />

<!-- HTML5, bad -->
<br>
```
- You need to explicitly close optionally closed elements, like `<p>` and `<li>`. This also makes your code more legible to people who're not familiar with HTML's special parsing rules. Example: 
```html
<!-- XHTML, GOOD -->
<ul>
  <li> Item 1 </li>
  <li> Item 2 </li>
</ul>

<!-- HTML5, bad -->
<ul>
  <li> Item 1
  <li> Item 2
</ul>
```
- Quotes around your attribute values are not optional. Example: 
```html
<!-- XHTML, GOOD -->
<div class="foo" />

<!-- HTML5, bad -->
<div class=foo></div>
```
- "Boolean attributes" are not allowed, and every attribute needs an actual value. Example: 
```html
<!-- XHTML, GOOD -->
<div hidden="hidden" />

<!-- HTML5, bad -->
<div hidden></div>
```

No other changes should be needed for HTML → XHTML conversion if you've been writing reasonable code.