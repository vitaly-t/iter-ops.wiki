**Added in v0.5.0**

All operators that take a callback function, support `state` (of type [IterationState]), as the last callback parameter, except for `distinct`, `last`, and `catchError`, because those do not need it.

It is there to help with special/complex processing logic, when the callback needs to keep intermediate processing data.

**Example:**

```ts
const i = pipe(
    iterable,
    filter((value, index, state) => {
        // state = {} / empty object, persisted through the iteration session for the operator,
        // so you can change the processing logic, based on the state.
    })
);
```

[IterationState]:https://github.com/vitaly-t/iter-ops/blob/main/src/types.ts#L58
