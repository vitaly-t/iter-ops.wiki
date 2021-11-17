## Equivalents for frequent operations and well-known operators.

**NOTE:** This is only for things not explicitly covered by the [API].

### Operations:

* [find (first)](#find-first)
* [find (last)](#find-last)
* [isEmpty](#isempty)
* [skipUntil](#skipuntil)
* [skipWhile](#skipwhile)
* [slice](#slice)
* [takeUntil](#takeuntil)
* [takeWhile](#takewhile)

### find (first)

Equivalent to `find(condition)` can have two forms...

* when we want just the final value:

```ts
pipe(iterable, filter(condition)).first //=> first matched item | undefined
```

* when we want to continue the pipe sequence:

```ts
pipe(iterable, filter(condition), take(1)) //=> one-value iterable with the matched item
```

### find (last)

Equivalent to finding the last matching value:

```ts
pipe(iterable, filter(condition), last())

// or even simpler:

pipe(iterable, last(condition))
```

### isEmpty

When you need to verify whether the resulting iterable is empty:

```ts
const i = pipe(iterable, operators...);
```

You can use `i.first === undefined` check, which is valid for as long as `undefined` cannot be a valid first value.
Otherwise, you will have to count the values explicitly:

```ts
const isEmpty = pipe(i, count()).first === 0;
```

And if you just want to add a default to an empty iterable, simply use [defaultEmpty] operator.

### skipUntil

Skipping until `condition` becomes `true` is the same as to `start` when `condition` becomes `true`:

`skipUntil(condition)` => `start(condition)`

### skipWhile

Skipping while `condition` is `true` is the same as to `start` when `condition` becomes `false`:

`skipWhile(condition)` => `start(!condition)`

### slice

For arrays, [slice(start, end)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) can take negative indexes, relative to the end of the array.
This is not possible with iterators, which can only go from start till end.

However, for any combination of positive indexes, we can replicate the behavior:

```ts
const s = 3, e = 7; // start + end indexes

pipe(
    iterable,
    start((_, index) => index === s),
    stop((_, index) => index === e - s)
);
```

### takeUntil

Taking until `condition` becomes `true` is the same as to `stop` when `condition` becomes `true`:

`takeUntil(condition)` => `stop(condition)`

### takeWhile

Taking while `condition` is `true` is the same as to `stop` when `condition` becomes `false`:

`takeWhile(condition)` => `stop(!condition)`

[API]:https://github.com/vitaly-t/iter-ops#api
[defaultEmpty]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/default-empty.ts