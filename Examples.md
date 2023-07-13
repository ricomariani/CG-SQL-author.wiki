This is an archive of interesting examples that can be helpful.

For contributors, it's helpful to create a complete example that you could drop into the `repl` directory and run with `go.sh`.
* There is a [Hello World](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#getting-started) sample in the docs
  * This goes over the bootstrap code you need as well
  * you can see a similar thing in the `sources/repl` directory, look at `go.sql` and `go.sh`
* [Parent Child Result Set](Parent-Child-Result-Set-Example)
  * The [Lua Codegen](Parent-Child-Result-Set-Lua-Codegen) for this is very interesting and fairly readable, this gives you a lot of insight as to how this works under the hood.  The C code is isomorphic.
  * In this example we create an overall result set (which we could return) and then iterate it
  * This presumes that you want the overall result set materialized
* [Parent Child With No Result Set](Parent-Child-With-No-Result-Set)
  * Result sets are useful if you want to return the results of entire query as a unit and use them durably, maybe even after the database contents have changed
  * If you don't need durable results, you can simply iterate results from a cursor, this uses much less memory
* [Using nested result sets to return records in a column](Rowset-with-embedded-objects-for-flexible-columns)
  * a single row result with either a select or the `out` statement gives you a flexible record
  * you can emit this record and then access it as usual
  * note that the record might be empty (no row is legal!)