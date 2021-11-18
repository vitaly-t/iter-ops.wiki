This library features a very simple structure and architecture.

Each operator here is simply a function that takes some parameters, and returns another function that takes the source iterable, applies the transformation to it, and returns a new iterable. This means that technically, you can execute any operator independently, outside the pipeline:

```ts
const i1 = concat(3, 4)([1, 2]);
const i2 = count()(i1);

console.log([...i1]); //=> [1, 2, 3, 4]
console.log([...i2]); //=> [4]
```

This however doesn't mean that you should ever be using it this way, because function [pipe] adds two important things:

* Strict type control in TypeScript, which you will lose, and have to resolve to `any`, which is quite bad.
* It extends the final iterable with property `first`, to simplify use of one-value iterables, plus method `catch`, so you can chain error handlers.

[pipe]:https://github.com/vitaly-t/iter-ops/blob/main/src/pipe.ts
