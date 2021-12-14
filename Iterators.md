Pipeline architecture in this library is built on strict type inference. We get this automatically from iterables, but with iterators, we cannot get type information even at run-time, unless we initiate iteration. This is why [pipe] does not accept iterators as the source.

The library has a helper function [toIterable] that can convert any sync/async iterator (or even a simple value) into an iterable object:

```ts
const data = [1, 2, 3, 4, 5, 6, 7, 8, 9];
let index = 0;

const it1 = {
    next() {
        if (index >= data.length) {
            return {value: undefined, done: true};
        }
        return {value: data[index++], done: false};
    }
};

const it2 = {
    async next() {
        if (index >= data.length) {
            return {value: undefined, done: true};
        }
        return {value: data[index++], done: false};
    }
};

toIterable(it1); // inferred type: Iterable<number>

toIterable(it2); // inferred type: AsyncIterable<number>
```

[pipe]:https://vitaly-t.github.io/iter-ops/index.html#pipe
[toIterable]:https://vitaly-t.github.io/iter-ops/index.html#toIterable
