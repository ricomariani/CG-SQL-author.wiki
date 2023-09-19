There are lots of cases where you have some native data that you want to bring into the CQL world.  There are many options for this sort of thing.  Here are some of the best ones:

1. You can expose your native data (whatever it may be) as a virtual table in SQLite.  If you do so, then you can read your data with regular `select` statements and you can use the power of SQLite to filter and shape it.  This can be a very powerful option and there are many vtable samples on the Sqlite web site.

2. You can wrap your data (whatever it is) in a CQL object and write native functions that extract the data.  This could give you sort of "one value at a time" access to your data.  For instance, if you had a native array of strings you could create a function `get_my_string(obj, i)` that gets the ith string. This is useful for simple data like arrays or dictionaries of integers, strings and so forth.  You could look at `cql_string_dictionary_find` and friends in `cqlrt_common.c` to see how this can be done.  `declare` these functions in CQL to tell the compiler about them.

3. You can `declare` procedures similar to the above. Procedures are a bit more flexible, they can have many `out` arguments but still have a simple ABI that is stable.  This also gives you void return options.  For instance, `cql_string_list_add_string` is declared as a procedure to CQL and implemented in native code.

4. You can use the dynamic cursors feature in functions to pass in a cursor and either read it or fill it in.  This is the best way to interoperate with cursors because the ABI is stable.  Cursor layout can change with compiler versions so you don't want to hard code the shape of cursors or rows in your native code but dynamic cursor arguments in functions tell you the type and layout of the cursor explicitly. You can check out `cql_cursor_format` for an example of a function that consumes a cursor creating a string.  You can check out `cql_deserialize_from_blob` for a function that fills in a cursor starting from a native data structure (a blob in this case).

You can do all of the above in Lua as well, and in many ways its easier because the Lua ABI is simpler.  Similar functions are present in `cqlrt.lua` that you can use as a model.  Obviously if you want your system to work for both, you'll have to build both.


## Don't Do This

One thing you probably shouldn't do:  In principle you could declare a procedure that produces a cursor.  Like so 

```
DECLARE PROC foo () OUT (x INTEGER, y INTEGER);
```

This procedure would have a signature that looks like this:

```
typedef struct foo_row {
  cql_bool _has_row_;
  cql_uint16 _refs_count_;
  cql_uint16 _refs_offset_;
  cql_nullable_int32 x;
  cql_nullable_int32 y;
} foo_row;

extern void foo(foo_row *_Nonnull _result_);
```
You might be tempted to declare your own `foo` and then implement it yourself in native code, letting CQL call the native code as usual.  

This is a bad idea.

It turns out that the shape of `foo_row` is not fixed. The compiler is free to change the layout over time and it has in the past.  In fact, the existing layout is known to be suboptimal so it's *likely* to change over time. So don't do this.  Use `dynamic_cursor` (option 4 above) instead.  This option gives you a structure that has the type and offset of each field in the cursor and is stable.

