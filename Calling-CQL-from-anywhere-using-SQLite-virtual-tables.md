One of the weaknesses of CQL procedures, and CQL itself, the chief weakness maybe, is that there are basically two worlds.  You either write procedures or you write SQL queries.  You can't call the procedures from within queries because SQLite doesn't "know" about procedures.  This significantly reduces the composability of procedures and it's not a problem that other stored procedure systems have in "real" SQL systems.

Contributor @grifx took a first huge step to fixing this problem in the `sqlite3_cql_extension` directory.  This work has been generalized to something that might might call "CQL Reflection".

The idea is that you might have some procedure that returns some kind of result and you'd like to be able to use this procedure inside of a SQLite query or maybe just call this procedure using SQLite as the interface.  Perhaps you're writing in `Go` or `Rust` and you don't want to use any custom interop.

So suppose you write a procedure like the following, the source of rows could be anything:

```sql
proc many_rows(x int)
begin
  cursor C like (x int!, y int!, z text!);
  let i := 0;
  for i < x; i += 1;
  begin
    fetch C using i x, i*100 y, printf("text_%d", i) z;
    out union C;
  end;
end;
```

You'd like to be able to then do `select * from many_rows(5)` in whatever SQLite context you want.  For instance, getting CQL to call itself via this contract looks like this:

```sql
-- declare the table valued function (see below, you can cut/paste this)
DECLARE SELECT FUNCTION many_rows(`x` integer) (`x` integer!, `y` integer!, `z` text!);

-- now call it...

-- generate 5 rows and verify them all
let wanted := 5;
declare LL cursor for select * from many_rows(wanted);

let got := 0;
loop fetch LL
begin
  printf("%d %d %s\n", LL.x, LL.y, LL.z);
  EXPECT_EQ!(LL.x, got);
  EXPECT_EQ!(LL.y, got*100);
  EXPECT_EQ!(LL.z, printf("text_%d", got));
  got += 1;
end;
EXPECT_EQ!(got, wanted);
```

Obviously CQL doesn't need help calling itself, but it is great for making test cases.  But using this same approach, SQLite interoperability from *any* language/runtime could have called the `many_rows` procedure using it like any other SQLite table valued function.

Note: if the procedure doesn't return a result set but instead has an `out` argument, then you get a SQLite scalar user defined function and its return value is the `out` parameter.

To make this all happen there is a script `cqlsqlite3extension.py` which consumes the usual CQL JSON output. This script generates a shim to invoke the procedure via the SQLite virtual table interface.  An example shim is shown below, the illustrated code is literally the output from the tool except for some formatting tweaks for readability. Note that the output includes a CQL declaration as a comment to show you what the calling convention will be from SQLite. These comments were pasted into the test code to form the actual CQL declarations.
  
```c
// DECLARE SELECT FUNCTION many_rows(`x` integer) (`x` integer!, `y` integer!, `z` text!);
void call_many_rows(
    sqlite3 *_Nonnull db,
    int32_t argc,
    sqlite3_value *_Nonnull *_Nonnull argv,
    cql_result_set_ref *result)
{
  // Ensure output result set is cleared in case of early out
  *result = NULL;
  
  // 1. Ensure Sqlite function argument count matches count of the procedure in and inout arguments
  if (argc != 1)
    goto invalid_arguments;
  
  // 2. Ensure sqlite3 value type is compatible with cql type
  if (!is_sqlite3_type_compatible_with_cql_core_type(sqlite3_value_type(argv[0]), CQL_DATA_TYPE_INT32, cql_true))
    goto invalid_arguments; // x
  
  // 3. Marshalled argument initialization
  cql_nullable_int32 x = resolve_nullable_integer_from_sqlite3_value(argv[0]);
  
  // 4. Initialize procedure dependencies
  many_rows_result_set_ref _data_result_set_ = NULL;
  
  // 5. Call the procedure
  many_rows_fetch_results(
    &_data_result_set_,
    x
  );

  // 6. Cleanup In arguments since they are no longer needed
  
  // 7. Ensure the procedure executed successfully
  
  // 8. Resolve the result base on:
  //   (A) The rows of the result_set, if any
  //   (B) The first outtie argument (in or inout) value, if any
  //   (C) Fallback to: null
  //
  // Current strategy: (A) Table valued function that exposes the result set
  *result = (cql_result_set_ref)_data_result_set_;
  goto cleanup;
  
  invalid_arguments:
  return;
  
  cleanup:
  // 10. Cleanup Outtie arguments
  /* Avoid empty block warning */ ;
}
```

Essentially the above takes the `argc`, `argv` from SQLite that represents the arguments and:
 * validates them
 * converts them to CQL native types
 * calls the procedure
 * flows the result back to SQLite


To make this happen you only need to register the user defined functions, a function to do this is also generated:

```c
int sqlite3_cqlextension_init(
    sqlite3 *_Nonnull db,
    char *_Nonnull *_Nonnull pzErrMsg,
    const sqlite3_api_routines *_Nonnull pApi)
{
  ...

  aux = cql_rowset_create_aux_init(
    call_many_rows,
    "CREATE TABLE many_rows([x] integer, [y] integer, [z] text, [arg_x] integer hidden)");

  rc = register_cql_rowset_tvf(db, aux, "many_rows");

  if (rc != SQLITE_OK) return rc;

  ...
}
```

So to make this all work, you only need some native code solution to call `sqlite3_cqlextension_init` before your SQLite stuff starts to use the table valued functions.  But that's it. `sqlite3_cqlextension_init` registers all the procedures that were in the input JSON.  Note that since the input is just JSON it's not hard to winnow it to a subset of your choice, or merge JSON files as you see fit.  The JSON schema is pretty simple. 

Additionally, `cqlsqlite3extension.py` itself is very approachable so it can be customized, and just like that, `select * from many_rows(5)` is possible!

Now I mentioned that SQL has no need to call its own procedures but this isn't quite correct.  Normally SQLite can't invoke CQL procedures so it limits their composability within queries.  With the extra step above you can expose as many procedures as you might like to SQLite and thereby use them within other queries, joining, sorting, filtering, and so forth in rich ways.  This can result in a lot more clarity and provides a useful runtime alternative to CQL shared fragments.

Combining macros, fragments, and now runtime composition you should be able to do lots of clean factoring and still get a type safe solution with lots of compile time error-checking even if you are only using CQL itself. But you also get excellent cross language interoperability using this method. For instance the SQLite helpers for Java could directly invoke procedures with no new JNI. Effectively SQLite is providing the native binding.  Any SQLite enabled language can do this provided you have the means to register the extensions somehow.

The `sources/sqlite3_cql_extension` directory has all the necessary code and a demo script, which doubles as the test cases.

See https://github.com/ricomariani/CG-SQL-author/pull/171 for more details.