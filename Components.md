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

# Usage in templates

You can substitute the element name with a slotted raw Component class in templates to use them without registering explicitly them: 

```ts
import { VisitorDemo } from "./VisitorDemo.js";

document.body.append(html`
  <h1> Visitor Demo </h1>
  <${VisitorDemo} />
`.content);
```

The `VisitorDemo` class gets automatically registered as a custom element using the [Web Components API](https://developer.mozilla.org/en-US/docs/Web/Web_Components). It will receive the name `visitor-demo-${uid}`. A unique ID is appended to the name of automatically registered components to avoid namespace collisions. Note that if you use the same component in other templates, it won't be re-registered and will instead reuse the previously registered one.


# `register()`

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


# Styling components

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


# Passing props

_[to be written]_