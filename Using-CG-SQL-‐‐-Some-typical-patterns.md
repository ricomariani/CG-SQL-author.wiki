
## Background and Context

The documentation is full of useful information about the language but doesn't really speak to how CG/SQL should be used in the context of a larger system.  A typical use-case is to provide some kind of data-access layer to an underlying database with some kind of flexible API.  It turns out that the CQL language is quite good for this because that's pretty much what it was designed for.  Its crucible was Meta's Messenger application and in particular the data access layer for messaging.  It ended up being used in virtually every Meta application directly or indirectly to drive messaging and so its features are largely about creating data access platforms like this.

The particulars of how your system will work will depend on a number of factors.  Like for instance, do you want to do synchronous database queries on your UI thread?  Messenger decidedly did not, and so database access was done with async wrappers around CQL procedures.  The docs have no examples of this, largely because making such examples really is beyond the scope of the language itself and depends entirely on what kind of thread model you want.  But it's no accident that CG/SQL as a very simple ABI.  The entire point of this is to make it so that you can call a CQL procedure from pretty much any context with simple arguments.  You don't need to know complex binary layouts.  If there are any "object" types they are pretty much *your* object types and they are opaque to CQL so they mean whatever you want them to mean.  Meta introduced dictionary and list types for instance, you can too.  There are helpers for this if you want them but when such things become pervasive, they materially affect the ABI.  So I wouldn't go crazy with lots of types.

The most flexible type in CG/SQL is the result set and each result set that is created comes with a complete strongly typed API for accessing it. Indeed, pretty much everything in CQL is strongly typed.  It is not a dynamic language, even though the underlying SQLite runtime can be somewhat dynamic (e.g., statements are not really strongly typed and could be composed from strings to create whatever).  Passing around string fragments to create dynamic queries is anathema to how the CQL language works, so you'll find yourself swimming against a very strong current if you try to use dynamic parameters like that.

## Creating Collections If You Want Them

There is no law that says you can't bundle a bunch of things into an array and have a procedure that inserts an array of them.  There is no standard array object mind you, but it's trivial to make one if that is what you need.  There are examples in the runtime itself such as `cql_string_list_create` and `cql_string_list_add_string` and so forth which are used internally by the runtime for an example. Such helpers can be called directly from CQL with declarations like this:

```sql
-- you don't have to actually add this particular code it's part of the built-in declarations in cql.y
-- but if you made cql_blob_list yourself you would do this sort of thing.  These are used by the
-- schema upgrader system.  The code it creates has lists of strings.
DECLARE cql_string_list TYPE OBJECT<cql_string_list>;
DECLARE FUNCTION cql_string_list_create() CREATE cql_string_list;
DECLARE FUNCTION cql_string_list_get_string(list cql_string_list, index_ INTEGER NOT NULL) TEXT;
DECLARE FUNCTION cql_string_list_get_count(list cql_string_list) INTEGER NOT NULL;
DECLARE PROCEDURE cql_string_list_add_string(list cql_string_list, string TEXT NOT NULL);
```

You could similarly create lists of whatever you like.  You could even use blob storage to turn any records into a blob and then store arrays of blobs to accumulate work.  

I can't say this is always the best way to go. Remember that we're talking about SQLite as the backing store and so there is no network round trip associated a database operation.  This means it can be economical to have a stored procedure that just inserts a single order item rather than trying to do some complex batching thing like you might do in a different ecosystem.  As a result simpler procedures are often good enough, even "better".

But, for instance, if you wanted to use some builder patterns to set up work you could trivially create `cql_object_list_create` just like the string version above using the same helpers and then use it to hold arrays of blobs made by converting values to cursors and cursors to blobs which would be very flexible and not very verbose.  See Chapter 16 on [Blob Storage](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-16-advanced-blob-features).

In any case you'll want to make a decision about the currency you use to talk to your procedures and you might want to invest in some helpers for building that currency.  You could even automate the creation of the appropriate type-safe wrappers using the [JSON output](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-13-json-output). 

## Making a Writing Interface With CQL

The patterns you use with CQL are not so different than what you might use with say MySQL or SQL Server.  Procedures generally correspond to elementary business operations.  Things like "add this customer", "add this order item" and so forth.  If you invest in some collection types (see above) you can use those in procedures that insert say a bunch of "order items" but this may not be necessary at all.  Accumulating work in the database is a very reasonable option because everything is local.  For instance, in Messenger, when you send a message it is immediately queued to be sent so it's not lost.  There is an API to queue a message which stores the pending message in a task table, in fact there are several for different types of messages.  There are other APIs to read enqueued messages and move them through the process of being sent and acknowledged.  CQL is very good at reading its own data and then further mutating it so the pattern of:
* persist some work and then
* schedule more work to be done asynchronously later
* repeat until fully processed

is very reasonable and easily done.  CQL is very good at calling native helpers to schedule asynchronous work for instance.  One `DECLARE PROC` or `DECLARE FUNCTION` and you're in business.

If you are going to do any non-trivial writing, I highly recommended that you use the [`PROC SAVEPOINT`](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#the-procedure-savepoint-statement) BEGIN`/`END` pattern.  This pattern creates a scope that is automatically rolled back in case of error and nests well.  You don't have to remember to roll back yourself and it will enforce that you use `ROLLBACK RETURN` or `COMMIT RETURN` if you try to do an early out.  All of this will save you bugs.  The creation of this pattern was not an accident.

## Making a Reading Interface With CQL

Probably you're creating a data access layer that is going to be used by something else that is going to be doing some display logic.  Maybe it's viewing customer data or order data or something like that.  It's normal for the view layer to consume result sets and that's why there is a type safe wrapper for each result set type ready to use as part of the code generation.  Normally there is a procedure `foo` that selects some data and then `foo_fetch_results` which enumerates the results and materializes a result set.  The `foo_fetch_results` procedure is what your view layer will consume.

The design theory goes something like this.  Your view layer only consumes result sets and for the most part it shouldn't know or care how they got created.  It can work with a result set for days, weeks, years.  As long as it wants to.  The result set has in it everything the view layer needs to do its job.  Maybe it needs more than one such result set but in aggregate the results do the job.  The view layer should not be doing ad hoc database reads as part of its job.  To do so is problematic because what you read at any given moment may or may not make sense compared to what you have stored in your result sets.  Your view layer should be working with some version of the universe as it existed at some moment.  At some point, probably much sooner than a week or a year and more like a few seconds, or a minute, something interesting will happen like new data will arrive from the network.  When it is inserted, part of the writing layer should create a notification that there has been a change.  At that point, when its convenient, the view layer can refresh its state, switching from one consistent state to the next.  Maybe with a slick animation if it wants to do that.

They view layer might want to wait a bit because maybe a flurry of changes is coming in.  Or it might want to be super eager because its critical to show each change.  That sort of thing is entirely up to you and your needs.

To make all this kind of reading possible you just need simple stored procedures that consist pretty much of a single select statement that creates the rowset you need.  But in general, with a combination of select statements, cursors and `OUT UNION` (See [Chapter 5](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-5-types-of-cursors-shapes-out-and-out-union-and-fetch) any data shape can be created from any set of sources.

## Providing More Read Flexibility

While it is _possible_ to write a new stored procedure for each result set that you might need, that is going to get old fast.  Invariably there are related result sets for view contexts that show similar data, or projections, reorderings, filterings, or some other such combinations.  And perhaps you have a desire to try out some new way to fetch the data that is more economical, maybe even optionally include some pieces of data in an experimental version.  This could all be done with procedures and IF conditions and so forth but again this would get very old and the amount of SQL you would have to maintain would start to explode.

This is where [Shared Fragments](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-14-cql-shared-fragments) come into the picture.  Shared Fragments provide a way for a data layer developer to create reusable pieces of logic that have parameters and also have template-like substitution.  So, for instance, you can create a utility fragment that reads data from any of several views of similar shape and selects all the rows that have some value greater than x.  

```
DECLARE INTERFACE view_shape (x INTEGER, t TEXT);

[[shared_fragment]]
CREATE PROC get_stuff (_x INTEGER)
BEGIN
  WITH
  source (x, t) LIKE view_shape
  SELECT *
    FROM source AS S
    WHERE S.x > _x;
END;
```

As shown in Chapter 14, the `get_stuff` fragment can be used in the context of any sql statement (usually select statements) to incorporate this logic.  It becomes a CTE where you specify the value of x and also the table that is supposed to play the role of `source` which must match the shape `view_shape`.

```
-- this is silly but you get the idea
CREATE VIEW my_view AS SELECT 1 AS x, 'foo' AS t;

WITH
get_stuff (x, t) AS (CALL get_stuff(5) USING my_view AS source)
SELECT * FROM get_stuff;
```

The point of all of this is that you can make useful fragments which you can then assemble to create the actual results you need.  Fragments can include conditions on their parameters so that you can run one of several pieces of SQL to do the job.  This means that for instance you can have a parameter that if true adds another join to get some useful data and if false simply returns nulls where that data would be.  Hence you can conditionally include new data while keeping the overall shape and type of the result.  The net of this is a very flexible reading system that works well in the presence of experiments and still performs well.  The text of shared fragments is, as the name indicates, shared, so that there is typically only one copy of the text (up to name substitution).

Shared fragments in their most basic form give you composable parameterized views with no schema cost and shared text.

So, the developers working on your data layer might choose to create mainly shared fragments and maybe a few sample procedures for the view layer knowing that view developers can trivially compose the shared fragments to create whatever view shapes they need.  Big or small.  This leaves a lot of decisions about what to fetch in the hands of the people who most need to make that choice.  And, since shared fragment substitution is done at compile time (except for conditionals) there still only one SQLite query for the entire statement.  The cost of shared fragments is similar to the cost you would pay by using the CTEs.  The other costs (some string concatention) very small compared to the statement binding and execution.

## Testing

There is more written here in the documentation, see [Chapter 12](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-12-testability-features).  The main thing you have to know is that the best way to test CQL is with more CQL.  CQL can easily create dummy data, and it can call your procedures in whatever way you need to call them.  It can read results and result sets and verify them.  And CQL can also mock result sets so that your view layer can get mock data instead of real data if desired. See [Chapter 5](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-5-types-of-cursors-shapes-out-and-out-union-and-fetch) especially the `OUT UNION` form for totally fake data.

## Dynamic SQL, Filters, Extra Columns

As I mentioned above, CG/SQL is about compiled stored procedures with strong types.  It isn't about dynamically assembling SQL from predicates or query fragments provided in a UI.  It's terrible at that.  Although a hybrid solution might work well enough.  

Having said that, it is possible to do good quality queries with a lot of flexibility using conditional fragments.  You either include a data fragment or you don't.  Likewise, a fragment can apply filter or not based on arguments. In all these cases you have to know in advance what you might might need to fetch and what you might filter on.  

Also, it's important to filter carefully where a large amount of data might be involved.  For instance when considering the columns that are going to be constrained by indices for selectivity, if some are optional, you'll want to do with conditionals so that they are either constrained or not in any given query.  But in many cases there are columns that provide very little selectivity; in case you could do something much simpler like `WHERE (foo_required IS NULL or foo_required == T1.foo)` -- which won't use an index even if there one but is often just fine because either there is no such index anyway or else `foo` is not the most selective thing anyway so its index won't be used.

### Example: Conditional Filter

```sql
[[shared_fragment]]
CREATE PROC optional_constrain_x (_x INTEGER)
BEGIN
  IF _x IS NOT NULL THEN
    WITH
    source (x, t) LIKE my_view
    SELECT * FROM source AS S WHERE S.x = _x;
  ELSE
    WITH
    source (x, t) LIKE my_view
    SELECT * FROM source;
  END IF;
END;
```

Similarly a conditional fragment could be used to either do a join to get some columns or else provide default values (maybe NULL or 0) if the join is not requested.  The overall fragment always returns the same type but the SQL work to do so could be much less if optional things were not requested.  The combination of shared fragment CTEs sort of makes a pipeline for how the query will run.

## Summary

* create collections if you need them
* make your write operations similar to your elementary operations
  * possibly stage pending work
  * process your data further with more CQL to do any async work you might need to do
  * additional scrubbing could happen here, maybe with server-side validation or whatever you need
* set up your view system so that it can run on a group of result sets
  * update result sets as needed by change notifications
  * you can do this lazily
  * you can prototype new features by simply creating fake result sets and building UI then when you like it wire the data sources "for real"
* use shared fragments to consolidate shared SQL across many procedures
* use shared fragments to acquire data, filter data, conditionally filter data, conditionally acquire data, even sort or conditionally sort data.