**Equivalents for frequent operations and well-known operators.**

**NOTE:** This is only for things not explicitly covered by the [API].

---

* [find (first)](#find-first)
* [find (last)](#find-last)
* [forEach](#foreach)
* [skipUntil](#skipuntil)
* [skipWhile](#skipwhile)
* [slice](#slice)
* [takeUntil](#takeuntil)
* [takeWhile](#takewhile)
* [Border Values](#border-values) - `min` / `max` / `average`

### find (first)

Equivalent to `find(condition)` can have several forms...

* `pipe(iterable, first(condition))` - the simplest, and best-performing
* `pipe(iterable, filter(condition), first())`
* `pipe(iterable, filter(condition), take(1))`

### find (last)

Equivalent to finding the last matching value:

```ts
pipe(iterable, filter(condition), last())

// or even simpler:

pipe(iterable, last(condition))
```

And if you want `N` last matching values:

```ts
pipe(iterable, filter(condition), takeLast(N))
```

### forEach

Operator [tap] offers the same logic, to tap into each value, without changing the output.

### skipUntil

Skipping until `predicate` returns `true` is the same as to [start] once `predicate` returns `true`:

`skipUntil(predicate)` => `start(predicate)`, i.e. the `predicate` logic is the same

### skipWhile

Skipping while `predicate` is returning `true` is the same as to [start] once `predicate` returns `true`,
with reversed predicate logic: `skipWhile(predicate)` => `start(!predicate)`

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

// or in a shorter form:

pipe(
    iterable,
    skip(s),
    take(e - s)
);
```

### takeUntil

Taking until `predicate` returns `true` is the same as to [stop] once `predicate` returns `true`:

`takeUntil(predicate)` => `stop(predicate)`, i.e. the `predicate` logic is the same

### takeWhile

Taking while `predicate` is returning `true` is the same as to [stop] once `predicate` returns `true`,
with reversed predicate logic: `takeWhile(predicate)` => `stop(!predicate)`

### Border Values

* To produce a `min` value from an iterable of numbers:

```ts
import {pipe, last} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, reduce((p, c) => p < c ? p : c));

console.log(...i); //=> -2
```

* To produce a `max` value from an iterable of numbers:

```ts
import {pipe, last} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, reduce((p, c) => p > c ? p : c));

console.log(...i); //=> 9
```

* To produce `min` + `max` values in a single iteration:

```ts
import {pipe, reduce} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, reduce((p, c) => {
    p.min = c < p.min ? c : p.min ?? c;
    p.max = c > p.max ? c : p.max ?? c;
    return p;
}, {min: undefined as number, max: undefined as number}));
//=> Iterable<{min: number, max: number}>

console.log(...i); //=> { min: -2, max: 9 }
```

Note that in the above implementation, if your input has no values, you will get `{min: undefined, max: undefined}`.

* To produce an average value from an iterable of numbers:

```ts
import {pipe, reduce} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, reduce((p, c, idx, state) => {
    state.sum = (state.sum ?? p) + c;
    return p && state.sum / (idx + 1);
})); // it will produce `undefined` when the input is empty

console.log(...i); //=> 3.1666(6)
```

Alternatively, the average via `map` + `last` operators:

```ts
import {pipe, map, last} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, map((value, idx, state) => {
    if (idx) {
        state.sum += value;
        return state.sum / (idx + 1);
    }
    return state.sum = value;
}), last());

console.log(...i); //=> 3.1666(6)
```

The above alternative may be of interest, as it produces current averages (in case they are needed) throughout the iteration, which you can see by removing `last()`.

[API]:https://vitaly-t.github.io/iter-ops
[tap]:https://vitaly-t.github.io/iter-ops/functions/tap
[start]:https://vitaly-t.github.io/iter-ops/functions/start
[stop]:https://vitaly-t.github.io/iter-ops/functions/stop
