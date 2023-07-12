This is an archive of interesting examples that can be helpful.

For contributors, it's helpful to create a complete example that you could drop into the `repl` directory and run with `go.sh`.

* [Parent Child Result Set](Parent-Child-Result-Set-Example)
  * The [Lua Codegen](Parent-Child-Result-Set-Lua-Codegen) for this is very interesting and fairly readable, this gives you a lot of insight as to how this works under the hood.  The C code is isomorphic.
  * In this example we create an overall result set (which we could return) and then iterate it
  * This presumes that you want the overall result set materialized
* [Parent Child With No Result Set](Parent-Child-With-No-Result-Set)
  * Result sets are useful if you want to return the results of entire query as a unit and use them durably, maybe even after the database contents have changed
  * If you don't need durable results, you can simply iterate results from a cursor, this uses much less memory
