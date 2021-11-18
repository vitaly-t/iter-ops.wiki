**Some temporary to-do notes for myself**

* Add `catch` method to `IteratorExt` type, which upon the call would add `catchError` handler to the end of the sequence.

* Consider adding a custom operator example later on...

```ts
export function slice<T>(start?: number, end?: number): Piper<T, T> {
    return (iterable: Iterable<T>) => ({
        [Symbol.iterator](): Iterator<T> {
            const i = iterable[Symbol.iterator]();            
            const s = start ?? 0;
            const e = end ?? Number.POSITIVE_INFINITY;
            let index = 0;
            return {
                next(): IteratorResult<T> {
                    let a;
                    do {
                        a = i.next();
                        if (!a.done && index++ >= s && index <= e) {
                            return a;
                        }
                    } while (!a.done);
                    return {value: undefined, done: true};
                }
            };
        }
    });
}
```