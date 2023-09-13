If you look at all the sorts of code-things you can declare in CQL your head might explode.  Why do we need all these things? What's the point of all of this?  Here's a brief taxonomy.

## Functions

### "Normal" Functions

Functions always refer to something defined outside of the CQL language that CQL is supposed to let you call.  So you only declare them, there is no way to create them within the language.

So, if you have some function that takes an integer and tells you if it's prime you could declare it like so:

```
declare function is_prime(integer not null) bool not null;
```

This will generate a suitable prototype inline in the code and uses of the function will be type-checked.  If the output is Lua then the compiler simply emits the `is_prime` call just like that and the Lua environment should define it somehow.  If the output is C then `is_prime` is expected to be available at link time.

Functions always return a value.  If you want something that doesn't return a value, see below for the procedure options.

>NOTE: It's perhaps unfortunate, but totally normal, that some functions are only available in the SQL context and some only in the "native" context ("native" might mean Lua if using `--rt lua`).  This is another case where CQL shows its inherent two-faced nature.

### "Select" Functions

The `select` function form is saying something quite different, consider this:

```
declare select function is_prime(integer not null) bool not null;
```

This is saying to CQL, "you should assume there is a SQLite function `is_prime` that can appear in SQL contexts".  This function is either a built-in (possibly not natively supported by CQL, maybe an addition) or it could be a bespoke UDF that will be registered.  Either way CQL is being told that it exists, that is should be allowed, and how to type-check it.  

Note that (in both cases) the declaration does nothing other than tell CQL it should assume that the declared thing will exist.  CQL creates nothing.  It's up to user code to arrange for the linkage to work or for the UDF to be registered etc.

They are called "select" functions because they usually appear in a `select` statement.

## Procedures

CQL is in the business of creating these, but they can be declared and created in the language. Why both?

* It's possible that a procedure is defined in one file but used in another, the file that doesn't define should `declare` it
  * Normally you use `--generate_exports` to automatically create a "header file" you can include to access code defined elsewhere
  * This is super helpful because procedure declarations can be long, and nobody wants to type them twice and keep them in sync
  * Imagine if your C compiler auto-generated the function prototypes in `.h` files from the `.c` files, it's kind of like that.

* It's possible that a procedure is defined nowhere in CQL and only declared
  * In such cases this means that it's externally defined just like with functions above
  * Such an external function can receive the database pointer as a parameter, and return a status code
  * If it doesn't need the database it can also just be a void function

Procedures are more flexible than functions generally but more complex also:
 * They can return result sets
   * Just one row, or many rows
 * They can accept a database and return errors codes
 * They can have `out` arguments
 * all combinations of the above are possible (e.g., returns a result set but doesn't consume the database)
 * the declaration syntax has affordances for all this and it's very easy to forget one element, so `--generate_exports` is very helpful
 * the function prototypes in the .h file (or sometimes the .c file for private functions) clearly tell you the ABI if you are implementing a procedure by hand
 * the ABI is as simple as possible for exactly this reason, calling from native, or calling out to native



