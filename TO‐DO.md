Notes for myself on what might be outstanding...

* Operator `timeout` may still have some issues, need to investigate.
* Some documentation might be improved...
* Update the benchmarks
* Operator `wait` perhaps should just do nothing inside synchronous pipeline? Or perhaps it should check the value for being a promise, and throw only when it is a promise inside a synchronous pipeline.


