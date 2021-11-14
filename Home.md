### Code examples

The library supports sufficient set of operators, to implement any other composite logic.

Find below some examples of such composite logic.

#### Find the first matching element

```ts
import {pipe, filter, stop} from 'iter-ops';

const iterable = [1, 2, 3, 4, 5, 6, 7, 8, 9];

const start = 3, end = 7;

const r = pipe(
    iterable,
    filter((_, index) => index >= start),
    stop((_, index) => index - start + end === 0)
);

console.log([...r]); //=> 3, 4, 5, 6, 7
```

#### Slice logic

Standard [Array.slice] supports negative `start` and `end`, to access elements relative to the end of the array.

For an iterable, you would have to convert it into an array, in order to do the same, which is why `slice` wasn't
added to this library. But if we dispense with the negative inputs, we can implement it for any positive numbers,
as shown below.

```ts
import {pipe, filter, stop} from 'iter-ops';

const iterable = [1, 2, 3, 4, 5, 6, 7, 8, 9];

const r = pipe(
    iterable,
    filter(a => a === 5), // find the element equal 5
    stop((_, index) => index > 0) // stop iteration after first element
);

console.log(r.first); // prints 5


```

[Array.slice]:https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice
