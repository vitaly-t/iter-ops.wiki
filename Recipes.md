**Equivalents for frequent operations and well-known operators.**

**NOTE:** This is only for things not explicitly covered by the [API].

---

* [find (first)](#find-first)
* [find (last)](#find-last)
* [forEach](#foreach)
* [join](#join)
* [reverse](#reverse)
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

### join

Strings can be joined like this: `aggregate(a => a.join(separator))`, or you can define your own operator:

```ts
function join(separator?: string) {
    return aggregate(a => a.join(separator));
}
```

We do not have a dedicated `join` operator, because operator [aggregate] makes it more generic and flexible,
so you can have your own `join` operator that handles any type, and not just strings.

### reverse

Reversal is possible only on a complete dataset, which means you have to [aggregate] all values first:

```ts
pipe(iterable,
     aggregate(arr => arr.reverse()), // aggregate and reverse the entire array
     spread() // spread the array
    );
```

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

It will produce `{min: undefined, max: undefined}` when the input is empty.

* To produce an average value from an iterable of numbers:

```ts
import {pipe, reduce} from 'iter-ops';

const input = [3, 0, -2, 5, 9, 4];

const i = pipe(input, reduce((p, c, idx, state) => {
    state.sum = (state.sum ?? p) + c;
    return p && state.sum / (idx + 1);
}));

console.log(...i); //=> 3.1666(6)
```

It will produce `undefined` when the input is empty.

[API]:https://vitaly-t.github.io/iter-ops
[tap]:https://vitaly-t.github.io/iter-ops/functions/tap
[start]:https://vitaly-t.github.io/iter-ops/functions/start
[stop]:https://vitaly-t.github.io/iter-ops/functions/stop
[aggregate]:https://vitaly-t.github.io/iter-ops/functions/aggregate
