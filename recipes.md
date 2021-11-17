### Equivalents for frequent operations and well-known operators.


### find

Equivalent to `find(condition)` can have two forms;

* filter with that condition, and take the first item:

```ts
pipe(filter(condition)).first //=> actual matched item
```

* explicit 1-item limit inside the pipe:

```ts
pipe(filter(condition), take(1)) //=> one-value iterable with the matched item
```

### skipUntil

Skipping until `condition` becomes `true` is the same as to `start` when `condition` becomes `true`:

`skipUntil(condition)` => `start(condition)`

### skipWhile

Skipping while `condition` is `true` is the same as to `start` when `condition` becomes `false`:

`skipWhile(condition)` => `start(!condition)`

### takeUntil

Taking until `condition` becomes `true` is the same as to `stop` when `condition` becomes `true`:

`takeUntil(condition)` => `stop(condition)`

### takeWhile

Taking while `condition` is `true` is the same as to `stop` when `condition` becomes `false`:

`takeWhile(condition)` => `stop(!condition)`
