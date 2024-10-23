Some months ago generalized support for calling any CQL procedure from Java or .NET came into being.  Previously there was only code to read CQL result sets and it was up to you to call the procedures "somehow" and get those results. Once you had one, you could read it.  This left an obvious gap.  This came first to Java and then when .NET interop came along the same pattern was ported.  It's no exaggeration to say that the .NET interop code is the Java code converted line by line to the equivalent .NET pattern.  It even started with `cp -r`.

Still the demo code for both is full of testing patterns that make the code harder to read and hide the norm.  So here's a couple of samples.

## Java Demo

In Java you need to start with a database, you will likely want your own code for this but there is sample code that makes an in-memory database.

You'll need:

```java
import com.acme.cgsql.CQLDb;
import java.nio.charset.StandardCharsets;
import sample.*;
```
Then you can do this:

```
    // make an empty database (this can be replaced)
    CQLDb.open();

    // get result set handle
    long db = CQLDb.get();
```

You can now call a procedure:

```java

    // gets the outputs including the result set if there is one
    // and any out arguments plus the error code if there is one
    var results = sample.SampleJNI.JavaDemo(db);

    // results is itself a one-row result set,
    // so it's result sets all the way down

    if (results.get_result_code() == 0 {
      var outArg = results.get_out_my_out_arg(); 

      // this is a child result set if you like, it's the main one.
      var data = results.get_result_set();
      ...
    }
```

Now that we have our data we can read it like so:

```java
  int count = data.getCount();

  for (int i = 0; i < count; i++) {
    var n = data.get_name(i);  // your data
    var a = data.get_age(i);
    // print, store, display, etc.
  }
```

The CQL this is calling could be something like this:

```sql
proc JavaDemo()
begin
  select * from my_data;
end;
```

## C# Demo

The patterns are remarkably similar.  The C# ends up being a little cleaner because C# is more flexible on class shape.

