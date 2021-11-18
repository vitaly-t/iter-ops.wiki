This library has a very simple structure and architecture.

Each operator here is simply a function that takes parameters, and returns another function that can take the source iterable, apply the transformation to it, and return a new iterable. This means you can execute any operator independently, outside the pipeline:

```ts
const i1 = concat(3, 4)([1, 2]);
const i2 = count()(i1);

console.log([...i1]); //=> [1, 2, 3, 4]
console.log([...i2]); /=> [4]
```

