This is an archive of interesting examples that can be helpful.

* There is a [Hello World](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#getting-started) sample in the docs
  * This goes over the bootstrap code you need as well
  * You can see a similar thing in the [`sources/repl`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/repl) directory, look at `go.sql`, `go.sh`, and `go_query_plan.sh`
* There is a slightly more sophisticated sample application in the [`sources/demo`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/demo) directory 
  * Again, this comes with a simple harness to bootstrap the CQL
  * There is a `demo.sh` program to run the demo
* [Parent Child Result Set](Parent-Child-Result-Set-Example)
  * The [Lua Codegen](Parent-Child-Result-Set-Lua-Codegen) for this is very interesting and fairly readable, this gives you a lot of insight as to how this works under the hood.  The C code is isomorphic.
  * In this example we create an overall result set (which we could return) and then iterate it
  * This presumes that you want the overall result set materialized
* [Parent Child With No Result Set](Parent-Child-With-No-Result-Set)
  * Result sets are useful if you want to return the results of entire query as a unit and use them durably, maybe even after the database contents have changed
  * If you don't need durable results, you can simply iterate results from a cursor, this uses much less memory
* [Using nested result sets to return records in a column](Rowset-with-embedded-objects-for-flexible-columns)
  * A single row result with either a select or the `out` statement gives you a flexible record
  * You can emit this record and then access it as usual
  * Note that the record might be empty (no row is legal!)
* [Appendex 10](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#appendix-10-cql-working-example) contains a complete working example
  * This shows interop between C and CQL as well as assorted SQL operations and rowset access
* A simple demo for Lua codegen along with various tests is in the [`sources/lua_demo`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/lua_demo) directory
  * There are various samples in that directory the demo script runs them all
  * It also executes the [`run_test.sql`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/test/run_test.sql) test cases
  * Naturally, you need to install Lua and the Lua SQLite library on your system for this to work
  * `demo.sh` will run it
* A simple demo for Java codegen and JNI bindings to result sets can be found in the [`sources/java_demo`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/java_demo) directory
  * Note that an open opportunity here is to generate the java and JNI to call the procedure to get results sets automatically; presently the java generation only creates wrappers to help you read data out of results sets, you have to do the JNI to get those result sets yourself
  * The example code shows you how to do this in one case, but it isn't generalized (it could be)
  * `demo.sh` will run it
* A simple demo that uses `cqlrt_cf` the CoreFoundation version of the runtime is in the [`sources/cqlrt_cf`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/cqlrt_cf) directory
  * This code really only works on MacOS as it requires CoreFoundation
  * I have made attempts to use CFLite open source as an alternative to get the code to run on Linux but that went badly
  * If you want to see how to do ObjectiveC wrappers with `--rt objc` and a little glue, this is the source code for you
  * `make.sh` will build and run it
* The code that verifies the AST and code-gen output of the compiler is itself written in CQL and is interesting
  * This code can be found in [`sources/tester`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/tester) and it can be rebuilt using the `regen.sh` command
  * This code runs on every execution of `test.sh` and `cov.sh` as the primary verification tool
  * It includes a main and database helpers in `dbhelp.sql`
  * Note that it is not auto-updated so that we do not try to use a potentially broken CQL compiler to create its own tester
  * Many rowset access concepts are demonstrated by this bit of code

>For contributors, it's helpful to create a complete example that you could drop into the [`repl`]((https://github.com/ricomariani/CG-SQL-author/tree/main/sources/repl) directory and run with `go.sh`.
