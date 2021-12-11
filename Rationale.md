This page is being written... check back later

---

If you look at the [Benchmarks], synchronous iteration can outperform asynchronous 200x times over. This should be a strong indication of just how bad an idea it is to treat synchronous and asynchronous iterables as one. And yet this exactly what you are getting within frameworks like `rxjs` and some others, where performance is sacrificed to the convenience of processing unification.



[Benchmarks]:https://github.com/vitaly-t/iter-ops/tree/main/benchmarks
