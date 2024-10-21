## 10/21/2024 Update

Four significant bits have been added since the last update:

* I added builtin support for all the json_* methods, the SQLite documentation on those is pretty complete so I encourage you to review that for the meaning of each one.  I had to add CQL syntax for the `->>` operator to specify the type of the thing you are extracting otherwise the type calculus in CQL becomes useless.  You write   `foo ->> ~int~ 'x'` which implies the path `'x'` will be an integer.  Note this is not a cast it's just specifying how you want the type system to proceed.  The others are more normal.  The function is are Chapter 8 of the docs.

* I reworked all of the pipelined operators support so that instead of using a naming convention you specify how you want any given operator to be implemented with the `@op` statement.   This is detailed in Chapter 3 and 8 (expressions and functions).  The net of it is that the pipeline operator `:foo` can be mapped to any function like `your_foo`.  Similary the operators `.`, `[]`, `->`, `||`, `<<`, and `>>` can be remapped with `@op`.

* I added general purpose methods for boxing any value into an object and then unboxing back to the value.  I added similar methods for access the fields on any cursor by index.  These go `@op` overloads to make them easier to use.

* .NET support finally came to CQL and you can now automatically generate .NET wrappers just like you can for JNI.


## 5/12/2023 Update

After many years of procrastination, I finally built a general purpose JNI adapter that lets you call most stored procedures from Java without writing any manual JNI code. The exception is generic object arguments which are not supported as they are always domain specific.

The `java_demo/README.md` file has abundant details and `cqljava.py` does all the heavy lifting. It is extensively commented.

The upshot is that you can make any procedures you like, create the JSON for those files using `cql -rt json_schema --in foo.sql`, and then run `cqljava.py` on those JSON files to create the `.java` and `.c` files necessary to do JNI to those procedures.  The generated code supports
result sets with `out`, `out union` and `select` as well as `out` and `inout` arguments.  There are a variety of test cases in the demo

Give it a whirl.

## 11/22/2023 Update

* There is general support for pre-processing features, see [Chapter 18](https://ricomariani.github.io/CG-SQL-author/docs/user_guide/18_pre_processing/) for details
  * The main operations are `@include`, `@ifdef`, `@ifndef`, and `@macro`
  * Use of the C pre-processor has been banished from the test suite, only a few example directories still use it
* There is general support for `quoted identifiers` in most places that a SQL name might appear, this is almost everywhere as it turns out, there are some holdouts but I will generalize this support to "everywhere" over the next few months
  * Present exceptions include procedure, function, and cursor names, basically things that never need to be a SQL name
  * This also gives you a way to use identifiers that would otherwise be tokens without introducing ambiguity into the language
  * All the various code-generators needed at least some enlightenment to work with `quoted names` but that has been done
  * See https://github.com/ricomariani/CG-SQL-author/issues/52 for notes on how this happened
* I have strengthened the pattern matching in the verification tool so that test matches can be forced to be exactly in the order specified
  * This required quite a lot of test maintenance, but the result is that the AST match is much better, and matches developer expectations
* Some minor generalizations to support `x in ()` and the `create view x(a,b,c)` form
* Thanks to @grifx, [Github Actions](https://github.com/ricomariani/CG-SQL-author/actions) have been added to the project including
  * Builds with different compilers
  * Builds with ASAN
  * Builds for the Amalgam
  * Builds with code coverage
  * Document publication, creating a [web site](https://ricomariani.github.io/CG-SQL-author/docs) from our markdown
  * Many thanks to @grifx for this work!



## 8/8/2023 Update
* I have a standard implementation of the backing table helper methods in the normal runtime
 * There are equivalent versions in Lua but the storage format is not the same as the native version, it is enough to make the tests all pass though
* The bcreateval and bupdateval versions support null values, to save space they represent null by the absence of a value for a given field id
 * a field can be removed by setting its value to null
 * there are many sanity checks on arguments
* None of the functions have been written to handle corrupt blobs in the database
 * the code could be hardened to assume that the blob is "hostile"
* The representation of the value blobs is very straightforward, it assumes a smallish number of columns and so it favors density and a linear search over more complex data structures

## 7/8/2023 Update
* I removed the `--rt udf` output type and replaced it with a simpler solution
  * the `--rt query_plan` output now directly creates the necessary UDF stubs with a runtime helper `cql_create_udf_stub`
  * I removed the various tests and test artifacts for `--rt udf` and fixed the REPL scripts to not use the UDF pass
  * I fixed the various references to --rt udf in the comments and the docs
  * I implemented a Lua version of `cql_create_udf_stub` in `cqlrt.lua`
     * query plans can now be generated with Lua even if they have UDFs (this would have failed before)
  * I added a test case for this to the `lua_demo` directory

## 6/2/2023 Update

* I've been working here and there on a variety of things to get the documents working again, most importantly the internal links.  
  * There were many references to the cgsql.dev website version of the documents and I had to repair all of those.  
  * This is going to be a bit of an ongoing process for a while.  
  * The railroad diagram pipeline needed work as well to host it all on github but I think I've got that working as well.
  * There is (obviously) a wiki now

* @timch326 has been pretty active:
  * he reported https://github.com/ricomariani/CG-SQL-author/issues/2 which required several fixes in the query plan output.  Nothing too shocking but this area is bound to have more issues, it's simply not tested nearly as heavily as the other areas of the project are
  * he gave us https://github.com/ricomariani/CG-SQL-author/pull/1 which removed the deprecated classic fragments (saving me a ton of work, thank you)
  * he gave us https://github.com/ricomariani/CG-SQL-author/pull/3 which fixed additional query plan generation problems
  * we might get a little more love in this area, Tim indicted he knows a few other issues of this ilk we can fix

* I've cleaned up the query plan JSON output and make a grammar for it like the other JSON output
  * see [query plan output](https://ricomariani.github.io/CG-SQL-author/diagrams/query_plan_railroad_diagram.html)

* I've enabled the backed tables tests in the lua output, [26f9aeb5bd0377308f997739aa52f510f7f5cc80](https://github.com/ricomariani/CG-SQL-author/commit/26f9aeb5bd0377308f997739aa52f510f7f5cc80)



