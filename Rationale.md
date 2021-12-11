This page is being written... check back later

---

If you look at the [Benchmarks], synchronous iteration can outperform asynchronous 200x times over. This is a strong indication of just how bad an idea it is to treat synchronous and asynchronous sequences as one. And yet, this exactly what you are getting within frameworks like `rxjs` and some others, where performance is sacrificed to the convenience of processing unification.

Also, in the real world applications, the amount of asynchronous processing will always be significantly lower than synchronous. Ignoring this means throwing performance and scalability under the bus. To design a good product, you need a clear picture of your data flow, in order to be able to improve on performance and scalability efficiently, and that does require separation of synchronous and asynchronous layers in your data processing.

Let's consider a good vs bad code examples below.

```ts
import {pipe, toAsync, filter, distinct, map, wait} from 'iter-ops';

const data = [12, 32, 357, ...]; // million items or so

const i = pipe(
    toAsync(data), // make asynchronous
    filter(a => a % 3 === 0), // take only numbers divisible by 3
    distinct(), // remove duplicates
    map(a => service.process(a)), // use async service, which returns Promise
    wait() // resolve each promise
);

for await(const a of i) {
    console.log(a); // show resolved data
}
```

The above makes a good example of how not to write code. We take a large amount of synchronous data, and start processing it as an asynchronous sequence.

Here's what the good code should look like:

```ts
import {pipe, toAsync, filter, distinct, map, wait} from 'iter-ops';

const data = [12, 32, 357, ...]; // million items or so

// syncronous pipeline:
const i = pipe(
    data,
    filter(a => a % 3 === 0),
    distinct()
);

// asynchronous pipeline:
const k = pipe(
    toAsync(i),
    map(a => service.process(a)),
    wait()
);

for await(const a of k) {
    console.log(a); // show resolved data
}
```

[Benchmarks]:https://github.com/vitaly-t/iter-ops/tree/main/benchmarks
