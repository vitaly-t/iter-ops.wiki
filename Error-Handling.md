This library supports explicit + implicit ways of adding error handlers.

### Explicit error handlers

You can handle upstream errors with [catchError] operator at the end of the pipeline:

```ts
pipe(iterable, operators..., catchError((error, index, lastValue) => {
    // handling the error (logging it, etc)

    // re-throw (or throw new) error, or return an alternative value
}))
```

Parameters passed into the error handler:

* `error` - the error that was thrown
* `index` - index of the value that we failed to retrieve
* `lastValue` - last value that we got successfully from the iterable, if there was any (`undefined` otherwise)

At the end, the callback is expected to do one of the following:

* Re-throw the `error` that was passed in
* Throw a new error
* Return a new alternative value of the compatible type (as emitted by the preceding operator)

### Implicit error handlers



[catchError]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/catch-error.ts
