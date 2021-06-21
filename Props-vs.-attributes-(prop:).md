By default, the things you pass into the template are attributes, much like in regular HTML. And much like in regular HTML, all attributes are `string`s. This means, that the following code will not work:

```ts
// !! BAD !!
const foo = html`
  <input type="checkbox" checked=${false} />
`;
```

The above example will not work, because attributes are always strings, and storing a `"false"` string into a checkbox `checked` attribute will not make it unchecked. The above example would look like this in vanilla JS:

```ts
const foo = document.createElement("input");
foo.setAttribute("type", "checkbox");
foo.setAttribute("checked", false); // Oops! You actually assigned a "false" string to it, and the checkbox is now checked!
```

Instead, you must use the equivalent JS property of the element to assign it using the `prop:` namespace:

```ts
// GOOD
const foo = html`
  <input type="checkbox" prop:checked=${false} />
`;
```

The above example would look like this in vanilla JS:

```ts
const foo = document.createElement("input");
foo.setAttribute("type", "checkbox");
foo.checked = false; // The checkbox is unchecked, as you'd expect
```

***

Attributes on `HTMLElement`s typically have a similarly named associated JS property. You can refer to [MDN for documentation on built-in attributes and properties](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement). Note that all native properties are available, even dangerous ones like `innerHTML`, and the value is assigned unprocessed. In other words, exercise the same level of caution you normally would when assigning to potentially dangerous attributes, and avoid using `innerHTML`. To avoid XSS vulnerabilities, user input should always be inserted as text using means provided by the library: 
```js
const userInput = reactive("");
const template = html`
  <input type="text" value=${userInput} />
  <!-- slotted (reactive) strings like these are safely escaped: -->
  Preview: ${userInput}
`;
```