You can handle upstream errors with [catchError] operator at the end of the pipeline:

```ts
pipe(iterable, operators..., catchError((error, index, lastValue) => {
    // handling the error (logging it, etc)

    // either re-throw error, or return an alternative value
}))
```


[catchError]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/catch-error.ts
