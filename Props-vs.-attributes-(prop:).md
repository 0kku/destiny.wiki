By default, the things you pass into the template are attributes, much like in regular HTML. And much like in regular HTML, all attributes are `string`s. This means, that this will not work:

```ts
// !! BAD !!
const foo = xml`
  <input type="checkbox" checked="${false}" />
`;
```

The above example will not work, because attributes are always strings, and storing a `"false"` string into a checkbox `checked` attribute will not make it unchecked. The above example would look like this in vanilla JS:

```ts
const foo = Object.assign(
  document.createElement("input"),
  { type: "checkbox" },
);
foo.setAttribute("checked", false); // Oops! You actually assigned a "false" string to it, and the checkbox is now checked!
```

Instead, you must use the equivalent JS property of the element to assign it using the `prop:` namespace:

```ts
// GOOD
const foo = xml`
  <input type="checkbox" prop:checked="${false}" />
`;
```

The above example would look like this in vanilla JS:

```ts
const foo = Object.assign(
  document.createElement("input"),
  { type: "checkbox" },
);
foo.checked = false; // The checkbox is unchecked, as you'd expect
```