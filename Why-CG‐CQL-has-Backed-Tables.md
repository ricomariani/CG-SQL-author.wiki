Backed tables made their entry to the system very quietly over six months ago.  This is largely because the necessary runtime support was only implemented in a skeletal fashion.  However, as of this writing better versions are in the works, so it makes sense to start talking about this interesting feature.

The code looks like this:

```
[[backing_table]]
create table backing(
  k blob primary key,
  v blob
);

[[backed_by=backing]]
create table backed(
  pk int primary key,
  flag bool not null,
  id long,
  name text,
  age real
);
```

This creates a "backed" table creatively named `backed` which uses the "backing" table also creatively named `backing` for its actual storage.  The backed table can be used like any other table, even though it doesn't physically exist in the schema.

## Purpose

Having seen this construction, the first question you might ask is "Why is this even interesting?  Why not just make a real table?"  This is another case where practical experience with the tools led us to a fairly complicated feature.

The interesting facts that lead us to do this work are these:

* every table you add to a Sqlite database contributes marginally to time it takes to open that database
* many databases, including the ones at Meta, have tables in them that are very simple
* in many cases, these tables have very few rows, classic examples of tables that use used to hold preferences
* in the motivating cases the total amount of data in the tables was actually less than the size of the schema (!)
* the deployment and upgrade systems have to deal with all these tables, we had over 100 such tables

