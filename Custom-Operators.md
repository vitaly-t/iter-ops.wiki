Internal implementation of all existing operators is mostly quite verbose, which you can see in the [source code](https://github.com/vitaly-t/iter-ops/tree/main/src/ops).

In some cases, you may want to create your own custom operator, by reusing an existing one, or by combining several operators. And here we show you how to do just that.

See also: [Custom-operator collection](https://gist.github.com/vitaly-t/2e2a658b532c89d7350de109229fed03).

## Using a single operator

When using a single existing operator, you can just forward into it:

```ts
import {aggregate, reduce} from 'iter-ops';

// joins strings with separator:
function join(separator?: string) {
    return aggregate(a => a.join(separator));
}

// groups objects by property value:
function groupBy<T>(predicate: (v: T) => string) {
    return reduce((acc: { [key: string]: T[] }, value: T) => {
        (acc[predicate(value)] ||= []).push(value);
        return acc;
    }, {} as { [key: string]: T[] });
}
```

Example of using `join`:

```ts
const i = pipe('word', join(','));

console.log(...i); //=> w,o,r,d
```

Example of using `groupBy`:

```ts
const input: { group: string, value: number }[] = [
    {group: 'first', value: 111},
    {group: 'second', value: 222},
    {group: 'first', value: 333},
    {group: 'second', value: 444}
];

const i = pipe(input, groupBy(a => a.group));

console.log(...i);
```

Output:

```js
{
  first: [ { group: 'first', value: 111 }, { group: 'first', value: 333 } ],
  second: [ { group: 'second', value: 222 }, { group: 'second', value: 444 } ]
}
```

## Using several operators

When using several existing operators, you need to provide a callback with chain:

```ts
import {distinct, map, Operation} from 'iter-ops';

// selects unique key-values, then remaps into just values:
function uniqueValues<T, R>(keySelector: (value: T, index: number) => R): Operation<T, R> {
    return i => {
        const k = distinct(keySelector)(i); // process + chain to the source iterator
        return map(keySelector)(k); // process + chain to the previous iterator
    }
}
```

Usage example:

```ts
const input: { value: number }[] = [{value: 1}, {value: 2}, {value: 3}, {value: 2}];

const i = pipe(input, uniqueValues(a => a.value)); //=> pick up unique object-values, and return just values

console.log(...i); //=> 1 2 3
```
