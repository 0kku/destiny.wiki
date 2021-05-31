`ReactivePrimitive`s are the most basic form of reactive values.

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


# Listening to updates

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


# Piping values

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


# Forcing an update

You can force an update event using the `.update()` method:
```ts
const foo = new ReactivePrimitive(42);

foo.bind(console.log); // logs 42

foo.update(); // logs 42 again
```

***

[← Previous: §1 Reactivity](https://github.com/0kku/destiny/wiki/Reactive-values) | [Next: §1.2 `ReactiveArray` →](https://github.com/0kku/destiny/wiki/ReactiveArray)