Aggregate - any function that takes accumulated values, to process and return the result.

Operator [aggregate] accumulates all values, then calls such aggregate function, and emits its result as a single value:

```ts
const i = pipe(
              iterable,
              operator1,
              operator2,
              ...,
              aggregate(values => {
                  // process list of values, and return the result
             })
);

const result = [...i];

// a single value with the result will be emitted,
// which means you can use i.first in place of [...i]
```

And when your aggregate function returns an iterable, and you want its values emitted into the pipeline, use [spread] operator after the [aggregate].

```
This page is currently being worked on, so please check back later ;)
```

[spread]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/spread.ts
[aggregate]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/aggregate.ts
