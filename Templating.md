You can create templates using the `html` and `xml` [template tags](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates_and_escape_sequences). These are aliases for each other. HTML parsing is no longer supported due to poor performance and quirky parser rules — the parser uses the stricter XML/XHTML syntax to parse your templates.

Here's a basic example:

```ts
const template = html`
  <div class="foo" />
`;
```

The core principle of the templating system is to lean heavily on the concepts provided by the platform and adding consistent syntax sugar — even when that principle unfortunately in some cases results in unfortunate DX. In return, this should allow you to leverage your pre-acquired knowledge of the DOM and allows the library to be as fast as it is.