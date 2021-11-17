### List of items that I'm considering adding.

* `isEmpty` as operator? Think about it;
* Add operator `takeLast(count)`
* Add operator `catchError<T>(cb(err: any, index: number, lastValue?: T)): Iterable<T>` - report any error, with the current index + the last successful value, which is `undefined` when `index = 0`.
* Add `catch` method to `IteratorExt` type, which upon the call would add `catchError` handler to the end of the sequence.
