You can create templates using the `html` and `xml` [template tags](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates_and_escape_sequences). These are aliases for each other. [HTML parsing is not supported due to inferior performance and quirky parser rules](https://github.com/0kku/destiny/wiki/XHTML-vs.-HTML5#why-no-html-parsing-support) — the library uses the browser's built-in [DOMParser](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser) with the `xhtml+xml` MIME type to parse your templates. See [notes on XHTML vs. HTML](https://github.com/0kku/destiny/wiki/XHTML-vs.-HTML5) for more details on using XHTML syntax.

Here's a basic example:

```ts
const template = html`
  <div class="foo" />
`;
```

The core principle of the templating system is to lean heavily on the concepts provided by the platform and adding consistent syntax sugar — even when that principle in some cases results in unfortunate DX. In return, this should allow you to leverage your pre-acquired knowledge of the DOM and allows the library to be as fast as it is.

You can use variables in both attribute value positions and in text content. Note that quotes are not allowed around slotted attribute values. Content text is inserted as a text node, meaning that you don't have to explicitly sanitize user input strings. If you pass in a reactive value in a slot, the DOM will automatically be kept up to date as the value changes. Additionally, if you pass reactive values to the value property of an input field, said reactive value will receive automatic updates from user input events.

```ts
const foo = "foo";
const bar = reactive("bar");

const template = html`
  <span id=${foo}>
    This is a story about ${bar}.
  </span>
`;
```

Note that partially applied attribute values are not allowed:

```ts
// BAD!

const foo = "foo";
const template = html`
  <div class="${foo} bar" />
`;
```

Instead, [compute](https://github.com/0kku/destiny/wiki/computed()) a new reactive value to be used as the value: 

```ts
// GOOD

const foo = "foo";
const template = html`
  <div class=${computed`${foo} bar`} />
`;
```