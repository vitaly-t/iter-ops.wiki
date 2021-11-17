### List of items that I'm considering adding presently.

* Extend operator `last` to accept an optional callback, to emit the last value
  that satisfies the predicate
* Add operator `takeLast(count)`
* Add operator `catchError<T>(cb(err: any, index: number, lastValue?: T)): Iterable<T>` - report any error, with the current index + the last successful value, which is `undefined` when `index = 0`.
* Add `catch` method to `IteratorExt` type, which upon the call would add `catchError` handler to the end of the sequence.
