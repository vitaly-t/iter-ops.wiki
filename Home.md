### Code examples

The library supports sufficient set of operators, to implement any other composite logic.

Find below some examples of such composite logic.

#### Find the first matching element

```ts
import {pipe, filter, stop} from 'iter-ops';

const iterable = [1, 2, 3, 4, 5, 6, 7, 8, 9];

const r = pipe(
              iterable,
              filter(a => a === 5), // find the element equal 5
              stop((_, index) => index > 0) // stop iteration just as first element found
          );

console.log(r.first); // print 5
```
