You can handle upstream errors with [catchError] operator at the end of the pipeline:

```ts
pipe(iterable, operators..., catchError((error, index, lastValue) => {
    // handling the error (logging it, etc)

    // re-throw the error (or throw a new one), or return an alternative value, of the same type
}))
```

Parameters passed into the error handler:

* `error` - the error that was thrown
* `index` - index of the value that we failed to get
* `lastValue` - last value that we got successfully from the iterable, if there was any (`undefined` otherwise)

The callback is expected to either re-throw the error at the end (or throw a new one), or return an alternative value, of the same type.

[catchError]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/catch-error.ts
