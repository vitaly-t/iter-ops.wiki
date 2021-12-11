This page is being written... check back later

---

If you look at the [Benchmarks], synchronous iteration can outperform asynchronous 200x times over. This is a strong indication of just how bad an idea it is to treat synchronous and asynchronous sequences as one. And yet, this exactly what you are getting within frameworks like `rxjs` and some others, where performance is sacrificed to the convenience of processing unification.

Also, in the real world applications, the amount of asynchronous processing will always be significantly lower than synchronous. Ignoring this means throwing performance and scalability under the bus. To design a good product, you need a clear picture of your data flow, in order to be able to improve on performance and scalability efficiently, and that does require separation of synchronous and asynchronous layers in your data processing.



[Benchmarks]:https://github.com/vitaly-t/iter-ops/tree/main/benchmarks
