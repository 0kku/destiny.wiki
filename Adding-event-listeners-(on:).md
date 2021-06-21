`on:eventName` adds an event listener to the element. It either takes a callback function, or an array containing a callback function and options — I.E: the arguments that `element.addEventListener()` would take after the first argument.

Example usage:

```html
<button on:click=${event => console.log("Event details: ", event)}>Click me!</button>

<container-block on:scroll=${[scrollHandler, {passive: true}]} />
```