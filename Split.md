Operator [split] offers a versatile way of partitioning data.

- it takes a predicate, to signal when values are to be split (default `split` logic);
- it supports option `toggle`, so one signal from predicate starts the new selection, and the next one ends;

By default, split values themselves are skipped. But options `carryStart` and `carryEnd` can change that.

[split]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/split.ts
