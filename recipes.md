### Equivalents for frequent operations and well-known operators.

#### find

Either filter with that condition, and take the first item at the end:

```ts
pipe(filter(condition)).first
```

Or use explicit 1-item limit inside the operator sequence:

```ts
pipe(filter(condition), take(1))
```

#### skipUntil

`skipUntil(condition)` => `start(condition)`

#### skipWhile

`skipWhile(condition)` => `start(!condition)`

#### takeUntil

`takeUntil(condition)` => `stop(condition)`

#### takeWhile

`takeWhile(condition)` => `stop(!condition)`
