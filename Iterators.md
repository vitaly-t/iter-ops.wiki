Pipeline architecture in this library is built on strict type inference. We get this automatically from iterables, but with iterators, we cannot get type information, unless we initiate iteration. This is why [pipe] does not accept iterators as the input.

However, helper function [toIterable] can convert any sync/async iterator (or a simple value) into an iterable object:

```ts
import {toIterable} from 'iter-ops';

const data = [1, 2, 3, 4, 5, 6, 7, 8, 9];
let index = 0;

const it1 = {
    next() {
        if (index < data.length) {
            return {value: data[index++], done: false};            
        }
        return {value: undefined, done: true};
    }
};

const it2 = {
    async next() {
        if (index < data.length) {
            return {value: data[index++], done: false};            
        }
        return {value: undefined, done: true};
    }
};

toIterable(it1); // inferred type: Iterable<number>

toIterable(it2); // inferred type: AsyncIterable<number>
```

Note that function [toIterable] triggers iteration, to get the first value - the only way to tell the type of iterator.
And if the iterator throws, you'll have an error outside the pipeline.

The function has a safety check, to simply return the input, if it is already an async iterable.

[pipe]:https://vitaly-t.github.io/iter-ops/index.html#pipe
[toIterable]:https://vitaly-t.github.io/iter-ops/index.html#toIterable
