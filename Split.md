Operator [split] offers a versatile way of partitioning an iterable.

- it takes a predicate, to signal when values are to be split (default `split` logic);
- it supports option `toggle`, so one signal from predicate starts the new selection, and the next one ends;

By default, split values themselves are skipped. But options `carryStart` and `carryEnd` can change that,
to indicate if you want start or end split values carried back or forward. Note that in standard `split`
mode, only `caryEnd` is used, while `toggle` mode uses both `carryStart` and `carryEnd`.

[The source code] contains detailed documentation.

[split]:https://github.com/vitaly-t/iter-ops/blob/main/src/ops/split.ts
[The source code]::https://github.com/vitaly-t/iter-ops/blob/main/src/ops/split.ts
