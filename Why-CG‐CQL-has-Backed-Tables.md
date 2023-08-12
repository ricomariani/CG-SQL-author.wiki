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

* every table you add to a SQLite database contributes marginally to time it takes to open that database
* many databases, including the ones at Meta, have tables in them that are very simple
* in many cases, these tables have very few rows, classic examples of tables that use used to hold preferences
* in the motivating cases the total amount of data in the tables was actually less than the size of the schema (!)
* the deployment and upgrade systems have to deal with all these tables, we had over 100 such tables

## How Do Backed Tables Help

The storage for a backed table is actually in the backing table, there is a key blob and a value blob and all the backed tables use that physical schema for the storage, no matter how many there are. More than one backing table can be created if this is helpful, each backed table can specify where its underlying storage goes.

* all the columns that are part of the primary key will end up in the key blob
* all the other columns end up in the value blob
* the blobs include a "record type" field that uniquely identifies the backing table and its identity
  * this record type is created by hashing all of the non-null column names and types (which of course includes the primary key columns)

As a first matter when CQL sees a statement like `select * from backed` it becomes `select [the stored columns] from backing where [the record type is correct]`

More specifically:

```
WITH
backed (rowid, pk, flag, id, name, age) AS (
  SELECT rowid, 
    bgetkey(T.k, 0), 
    bgetval(T.v, 1055660242183705531L), 
    bgetval(T.v, -9155171551243524439L), 
    bgetval(T.v, -6946718245010482247L), 
    bgetval(T.v, -3683705396192132539L)
  FROM backing AS T
  WHERE bgetkey_type(T.k) = -5417664364642960231L)
SELECT rowid, pk, flag, id, name, age
  FROM backed;
```

## How this works for read operations

There are UDFs `bgetkey` and `bgetval` that extract values from the key and value blobs respectively.  This is more expensive obviously than direct access of the columns but remember that this feature is designed to minimize schema initialization time and therefore process start time for cases where the data volume is low but schema is potentially very rich.  Access time is assumed to be low because the row count is very low.  The exact functions used can be configured with statements like `@BLOB_GET_KEY`, `@BLOB_GET_VAL` and so forth, the defaults functions are shown above.

`bgetkey` by default accesses key columns by column offset; Offsets work because the primary key has no optional columns.
`bgetval` by default accesses value columns by a field identifier.  The identifier is formed from the name and type of the field.  Such fields might not be present, especially if new nullable columns are added to the backed table.

CQL creates a suitable CTE for each backed table that is mentioned in a query.  This is very much like a SQL View that is created on the spot to extract the columns.  Having made the necessary CTE, the original query pretty much works as it was originally written.

## How this works for write operations

A similar sort of transformation happens when inserting or updating values:

```
WITH
_vals (pk, flag, id, name, age) AS (VALUES(1, 1, 100, 'a name', 35.5))
INSERT INTO backing(k, v) 
   SELECT
     bcreatekey(-5417664364642960231L, V.pk, 1), 
     bcreateval(-5417664364642960231L, 
          1055660242183705531L, V.flag, 0, 
          -9155171551243524439L, V.id, 2, 
          -6946718245010482247L, V.name, 4, 
          -3683705396192132539L, V.age, 3)
   FROM _vals AS V;
```

Now the helper function `bcreatekey` and `bcreateval` act to create the appropriate blobs.  Each includes the record type `-5417664364642960231L`.  For keys the arguments describe the value to put in the blob and its exact type (they are defined by `CQL_BLOB_TYPE_XXX`).

In the case of `bcreateval` the creation function also requires an identifier for each field.  And of course, these are the same values we saw earlier in the reading code.  The type values 0, 2, 4, 3 corresponds to boolean, int64, string, and float.

The general strategy for insert statements is to use the original form of the insert to create a CTE `_vals`.  Wherever the data to be inserted originally came from, it becomes the source of data for `_vals`.  Then a standard template is used to take that data and insert it into the backing table by constructing key and value blobs.  Default values for columns can appear in the result if they are present in the backed schema and not in the insert values, just like normal default values.

This sort of swizzling happens for select, insert, update, delete statements.

## More examples

The `delete` statement is readily converted from backed tables to backing tables.  Consider:

```
delete from backed where name = 'foo';
```

The simple `delete` above can be mapped very directly like so:

```
WITH
backed (rowid, pk, flag, id, name, age) AS (
 SELECT rowid, 
        bgetkey(T.k, 0), 
        bgetval(T.v, 1055660242183705531L), 
        bgetval(T.v, -9155171551243524439L), 
        bgetval(T.v, -6946718245010482247L), 
        bgetval(T.v, -3683705396192132539L)
  FROM backing AS T
  WHERE bgetkey_type(T.k) = -5417664364642960231L)
DELETE FROM backing WHERE rowid IN (SELECT rowid FROM backed WHERE name = 'foo');
```

The essential parts of the mapping are:
* the `backed` CTE is created just like in the select case, it is needed to resolve the `where` clause
* the `WHERE` clause of the delete becomes the `where` clause of an `IN SELECT` expression, which selects the `rowid` values to delete
* the `delete` is changed so that it deletes based on the `rowid` of the predicated rows

Finally, let's look at a simple `UPDATE` statement like this one:

```
update backed set name = 'foo', age = 55 where pk = 7;
```

The transformed SQL is using a combination of the techniques we've already seen to do the job:

```
WITH
backed (rowid, pk, flag, id, name, age) AS (
  SELECT rowid, 
     bgetkey(T.k, 0), 
     bgetval(T.v, 1055660242183705531L), 
     bgetval(T.v, -9155171551243524439L), 
     bgetval(T.v, -6946718245010482247L), 
     bgetval(T.v, -3683705396192132539L)
  FROM backing AS T
  WHERE bgetkey_type(T.k) = -5417664364642960231L)
UPDATE backing
SET v = bupdateval(v, -6946718245010482247L, 'foo', 4, -3683705396192132539L, 55, 3)
  WHERE rowid IN (SELECT rowid FROM backed WHERE pk = 7);
```

* the CTE for the `backed` table is emitted, we need this so that we can create the correct `where` clause for the update statement
* the `rowid` from the matching rows is selected out and this is used in an `IN` expression to select the rows to update
* the updated row values are used also with `bupdateval` to make a new value blob
* the updated values can include references to the existing values, for instance if the update had been `age = age + 1` then instead of `55` we would see `bgetval(v, -3683705396192132539) + 1` (the `age` field plus 1).

## Why are there separate functions for Keys and Values?

The key blob contains only not-null fields, and it must contain all of them.  This means the only way its size or layout can change is if the variable length fields change and this allows for significant optimization of the storage space and the field access -- you can reasonably use access-by-index.  If the primary key fields were to change at all then the record type would change rendering any old records obsolete (the record type is `-5417664364642960231L` in the sample).  Since the key blob is obviously expected to be part of a primary key, it's important that the same key column values are represented by the exact same blob, no matter what journey leads to the values. Any series of updates must produce the same blob that would result from directly creating those values using the `bcreatekey` function.  The `bupdatekey` function accomplishes this by always writing variable content in original column order.

In contrast, the value blob can represent fields that are null (it actually represents this by not storing them at all) and new nullable fields can be added to the schema without breaking existing value blobs.  The price for this flexibility is that you always have to search for fields to see if they are present.  Not-null fields of course must always be present, but since the value _might_ have missing fields all the fields have a field id associated with them (e.g., `1055660242183705531L` for `flag` field).  The value blob is not expected to be part of a primary key, although computed indices or constraints could be added if needed.  As a consequence, the value blob may more flexibly encode columns (e.g., the same field ids in different orders, or variable storage in a different order) with no issues.

So, in short, the value format allows for fields to be absent, and it allows for new nullable fields to be added without affecting the record type or otherwise requiring any change to stored values. Adding a new not-null field changes the record type again making any stored data moot.  Such changes effectively create a new logical table in the backing storage.  Note that you could orphan a lot of rows this way...  But a simple cleanup for the old hash value will do the job.  And, indeed, an upgrade script to store new default values and update the record types would also work.  Probably the easiest way to do such a migration is to make a new backed table, copy over the old data then delete all the rows in the old backed table.

## What happens to backed tables during schema upgrade?

Nothing.  These tables have no physical manifestation, only the backing table actually exists and its columns never change.  However, it is possible to add new indices to the backing table using computed columns. In this way excellent performance can be attained.

## How helpful is a field type index?

With the example above, the query `select * from backing` gives this plan:

```
QUERY PLAN
|..SCAN TABLE backing AS T
```

If we add this:

```
create index backing_index on backing(bgetkey_type(k));
```

Then we get this plan:

```
QUERY PLAN
|..SEARCH TABLE backing AS T USING INDEX backing_index (<expr>=?)
```
Which will be quite good as it selects only the rows of the correct type and if this is a small volume (as expected) the plan will be quite good because basically every kind of query will include a `where` clause something like `WHERE bgetkey_type(T.k) = -5417664364642960231L`

The following declarations will be needed to use the standard blob functions:

```
[[deterministic]] declare select function bgetkey_type(b blob) long;
[[deterministic]] declare select function bgetval_type(b blob) long;
[[deterministic]] declare select function bgetkey(b blob, iarg integer) long;
[[deterministic]] declare select function bgetval(b blob, iarg long) long;
[[deterministic]] declare select function bcreateval no check blob;
[[deterministic]] declare select function bcreatekey no check blob;
[[deterministic]] declare select function bupdateval no check blob;
[[deterministic]] declare select function bupdatekey no check blob;
```

Additionally, these UDFs must to be registered to use them; there is sample code for that in `sources/result_set_extension.c`

## Is it effective?

Many systems include some kind of affordance for generic schema to avoid table explosion.  Anywhere that the table type is going to give enough selectivity for joins and searches this will work out very well indeed.  If you also add indices on computed columns to the backed table, you can get very good results in a lot more cases.  If you were going to reach for something like a conceptual schema, then backed tables can be an excellent solution.