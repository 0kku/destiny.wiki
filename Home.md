# Destiny UI Documentation

## Templating

You can create templates using the `html` and `xml` [template tags](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates_and_escape_sequences). These are aliases for eachother. HTML parsing is no longer supported due to poor performance and quirky parser rules — the parser uses the stricter XML/XHTML syntax to parse your templates.

Here's a basic example:

```ts
const template = html`
  <div class="foo" />
`;
```

The core principle of the templating system is to lean heavily on the concepts provided by the platform and adding consistent syntax sugar — even when that principle unfortunately in some cases results in unfortunate DX. In return, this should allow you to leverage your pre-acquired knowledge of the DOM, and allows the library to be as fast as it is.

### Props vs. attributes (`prop:`)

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

### Adding event listeners (`on:`)

`on:event-name` adds an event listener. It either takes a callback function, or an array containing a callback function and options.

Example usage:

```html
<button on:click="${() => alert("Hi!")}">Click me!</button>

<container-block
  on:scroll="${[scrollHandler, {passive: true}]}"
></container-block>
```

### Calling methods on elements (`call:`)

`call:element-method` takes an array of arguments to be passed to the method being called, or a single argument to be called with. This is likely not something you'll need very often, and if you find yourself needing it, you should stop to think if you need to use it instead of using another approach.

Note that like all namespaced attributes, input is not optional and must be slotted with `${}` for performance reasons. To call something without arguments, pass in an empty array.

Example usage:

```html
<form call:requestSubmit="${[]}"></form>
```

### Getting a reference to the element

_Note: This is something you should normally never have to do._

Example:

```ts
const ref = new Ref;

ref.then(element => {
  console.log(element); // This is the HTMLDivElement you created
});

const template = html`
  <div destiny:ref="${ref}" />
`;
```

### Appending to DOM directly

## Reactive values

Reactive values are the basic building block for state when you use Destiny UI. These will offer you two-way data binding and thus ensure that your UI is always in sync with your application state.

### `ReactivePrimitive`

This is the most basic form of reactive value.

```ts
const foo = new ReactivePrimitive(42);
```

You can access and update the current value of a reactive primitive using the `value` property:

```ts
const foo = new ReactivePrimitive(42);

console.log(foo.value); // 42

foo.value /= 2;

console.log(foo.value); // 21
```

You can also update the value functionally if you prefer:
```ts
const foo = new ReactivePrimitive(42);

console.log(foo.value); // 42

foo.setValue(13);

console.log(foo.value); // 13
```

#### Listening to updates

You can bind a callback function to be called whenever the value of the reactive item is updated: 

```ts
const foo = new ReactivePrimitive(42);

foo.bind(value => {
  console.log(value);
});

foo.value *= 2;
```
Console output: 
```ts
42
84
```

You can also do the same using iterators: 
```ts
const foo = new ReactivePrimitive(42);

for await (const value of foo) {
  console.log(value);
}

foo.value *= 2;
```

#### Piping values

You can also create new ReactivePrimitive values from existing ones using `.pipe()`: 
```ts
const foo = new ReactivePrimitive(42);
const bar = foo.pipe(value => value.toString(16));
console.log(
  foo.value, // 42
  bar.value, // "2a"
);

foo.value *= 5;
console.log(
  foo.value, // 210
  bar.value, // "d2"
);
```
As you can see, `bar` will maintain its relationship to `foo` without you having to manually keep it up to date.

#### Forcing an update

You can force an update event using the `.update()` method:
```ts
const foo = new ReactivePrimitive(42);

foo.bind(console.log); // logs 42

foo.update(); // logs 42 again
```

### `ReactiveArray`

ReactiveArrays are useful for storing lists of associated data. These arrays can be mutated the same way normal arrays can be with methods like `splice`, `reverse`, and `push`, and using normal indexed assignment `arr[0] = 42`. You can also create new ReactiveArrays from existing ones the same you would with normal arrays using methods like `filter`, `slice`, and `map`. Finally, you can observe a ReactiveArray's state using familiar methods like `includes`, `every`, and `reduce`, which work similar to the equivalents in normal arrays, except that they return read-only ReactivePrimitives which update as the source array updates. 

### `reactiveObject()`

The `reactiveObject` method takes in an object and recursively converts each of its keys' values into reactive ones using the `reactive()` method.

### `reactive()`

The `reactive` method takes values of any type and converts them into reactive ones: 
- If the value is an array, it gets converted into a `ReactiveArray`.
- If the value is a Promise, it gets converted into a `ReactivePrimitive` that updates once the Promise resolves. Takes an optional `fallback` property in the optional options object as the second argument. 
- If the value is a non-function object, it gets passed to `reactiveObject()`.
- Otherwise the value gets converted to a `ReactivePrimitive`.

The second argument is an optional options object:

`options.parent?` Another reactive object to whom any reactive items created should report to when updating, so updates can correctly propagate to the highest level
`options.fallback?` A fallback value to be displayed when the initial value is a pending `Promise`

### `computed()`

When you want to compute new values from one or more reactive value, you'll want to use the `computed` method. The method takes a callback and returns a new readonly `ReactivePrimitive` whose value is updated with the return value of the callback whenever any of the reactive values used in the callback are updated.

Example: 

```ts
const a = reactive(42); // ReactivePrimitive<number>, current value 42
const b = reactive(13); // ReactivePrimitive<number>, current value 13
const c = computed(() => a.value + b.value); // ReactivePrimitive<number>, current value 55

a.value++; // 43
b.value *= 3; // 39

console.log(c.value); // 82
```

## Components

`Component` extends [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement). 

You can define a `template` field on the component, which should contain a template from the `xml`/`html` template function.

It's recommended that state associated to the component uses ES `#private` fields to avoid namespace collisions with the parent class, as the native HTMLElement comes with quite a few. However, state doesn't _have_ to be stored on the class: if you have global state that needn't be instantiated with the component, you can store it outside the class, or anywhere you'd like. Remember, the library doesn't use vDOM, so it doesn't matter where the state comes from, as long as it's a reactive value.

Example:

```ts
export class VisitorDemo extends Component {
  #who = reactive("visitor");
  #count = reactive(0);
  #timer = setInterval(() => {
    this.#count.value++;
  }, 1e3);

  disconnectedCallback (): void {
    clearInterval(this.#timer);
  }

  template = xml`
    <label>
      What's your name? <input type="text" value="${this.#who}" />
    </label>
    <p>
      Hello, ${this.#who}! You arrived ${this.#count} seconds ago.
    </p>
  `;
}
```

### Usage in templates

You can substitute the element name with a slotted raw Component class in templates to use them without registering explicitly them: 

```ts
import { VisitorDemo } from "./VisitorDemo.js";

document.body.append(html`
  <h1> Visitor Demo </h1>
  <${VisitorDemo} />
`.content);
```

The `VisitorDemo` class gets automatically registered as a custom element using the [Web Components API](https://developer.mozilla.org/en-US/docs/Web/Web_Components). It will receive the name `visitor-demo-${uid}`. A unique ID is appended to the name of automatically registered components to avoid namespace collisions. Note that if you use the same component in other templates, it won't be re-registered and will instead reuse the previously registered one.

### `register()`

You can also register components manually. This is similar to the native [customElements.define()](https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry/define) method, except that it will automatically generate a kebab-cased name from a PascalCased class name that the class passed in uses.

Example: 

```ts
import { VisitorDemo } from "./VisitorDemo.js";

register(VisitorDemo);

document.body.append(html`
  <h1> Visitor Demo </h1>
  <visitor-demo />
`.content);
```

### Styling components

You can style your components simply by inserting a `<style>` element into your template. The framework makes use of the [Shadow Root](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot), which means that CSS is always scoped to the component. You can use reactive items inside your style tags just like you can inside your other elements, which allows you to have your styles react to your application state.

Example:

```ts
class Foo extends Component {
  #color = reactive("pink");

  template = html`
    <style>
      h1 {
        color: ${this.#color};
      }
    </style>
    <h1> Hello, World! </h1>
    What color would you like the title to be? <input type="text" prop:value="${this.#color}" />
  `;
}
```

### Passing props

_[to be written]_