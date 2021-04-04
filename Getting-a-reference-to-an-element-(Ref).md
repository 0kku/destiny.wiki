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