Asynchronous iterables are fully supported by the library, with some considerations, as below.

The library enforces pipeline result to be consistent with the source iterable type:

* When the source iterable is synchronous, the end result must be synchronous
* When the source iterable is asynchronous, the end result must be asynchronous

Two special cases - operators [defaultEmpty] and [concat] make it possible to violate that rule, because they accept both synchronous and asynchronous iterables as parameters.

[defaultEmpty]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/default-empty.ts
[concat]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/concat.ts