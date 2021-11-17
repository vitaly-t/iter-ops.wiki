### Equivalents for frequent operations and well-known operators.

#### find

Equivalent to `find(condition)` can have two forms;

* filter with that condition, and take the first item:

```ts
pipe(filter(condition)).first //=> actual matched item
```

* explicit 1-item limit inside the pipe:

```ts
pipe(filter(condition), take(1)) //=> one-value iterable with the matched item
```

#### skipUntil

Skip until `condition` returns `true` is the same as to `start` when `condition` returns `true`:

`skipUntil(condition)` => `start(condition)`

#### skipWhile

Skip while `conidition` returns `true` is the same as to `start` when `condition` returns `false`:

`skipWhile(condition)` => `start(!condition)`

#### takeUntil

`takeUntil(condition)` => `stop(condition)`

#### takeWhile

`takeWhile(condition)` => `stop(!condition)`
