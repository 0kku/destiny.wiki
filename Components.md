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