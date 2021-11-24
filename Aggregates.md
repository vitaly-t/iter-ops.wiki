Aggregate - any function that takes accumulated values, to process and return the result.

Operator [aggregate] accumulates all values, then calls such aggregate function, and emits its result as a single value:

```ts
const i = pipe(
    iterable,
    ...,
    aggregate(values => {
       // process list of values, and return the result
       return 123;
    })
);

const result = [...i]; //=> [123]

// a single value with the result will be emitted,
// which means you can use i.first in place of [...i]
```

And when your aggregate function returns an iterable, and you want its values emitted into the pipeline, use [spread] operator after the [aggregate].

```ts
const i = pipe(
    iterable,
    ...,
    aggregate(values => {
       // process list of values, and return the result
       return [1, 2, 3]; // return an iterable
    }),
    spread() // emit preceeding values-iterables into the pipeline
);

const result = [...i]; //=> [1, 2, 3]
```

```
This page is currently being worked on, so please check back later ;)
```

[spread]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/spread.ts
[aggregate]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/aggregate.ts
