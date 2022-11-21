Internal implementation of all existing operators is mostly quite verbose, which you can see in the source code.

In some cases, you may want to create your own custom operator, by reusing an existing one, or by combining several operators. And here we show you how to do that.

When your custom operator needs to use just one existing operator, you can simply call it and return the result.

#### Example of a string-join operator:

```ts
function join(separator?: string) {
    return aggregate(a => a.join(separator));
}
```
