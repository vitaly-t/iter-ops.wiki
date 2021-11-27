Operator [split] offers a versatile way of partitioning data.

- it takes a predicate, to signal when values are to be split;
- it supports option `toggle`, to treat predicate signals as toggles;
- like for many other operators, its predicate comes with `state` support.

By default, split values themselves are skipped. But options `carryStart` and `carryEnd` can change that.

[split]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/split.ts
