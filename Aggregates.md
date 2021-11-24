Aggregate - any function that takes accumulated values, to process and return the result.

Operator [aggregate] accumulates all values, then calls such aggregate function, and emits its result as a single value:

```ts
pipe(
    iterable,
    operator1,
    operator2,
    ...,
    aggregate(values => {
        // process list of values, and return the result
    })
);
```

```
This page is currently being worked on, so please check back later ;)
```

[aggregate]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/aggregate.ts
