**Note, this feature was added in v0.5.0**

All operators support `state` (of type [IterationState]) as the last callback parameter, except for `distinct` and `last`.

It is to help with special/complex processing logic, when the callback needs to keep intermediate processing data.

```
...this page is a work in progress, will add more content here shortly.
```

[IterationState]:https://github.com/vitaly-t/iter-ops/blob/main/src/types.ts#L58
