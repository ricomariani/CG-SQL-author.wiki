
## Background and Context

The documentation is full of useful information about the language but doesn't really speak to how CG/SQL should be used in the context of a larger system.  A typical use-case is to provide some kind of data-access layer to an underlying database with some kind of flexible API.  It turns out that the CQL language is quite good for this because that's pretty much what it was designed for.  Its crucible was Meta's Messenger application and in particular the data access layer for messaging.  It ended up being used in virtually every Meta application directly or indirectly to drive messaging and so its features are largely about creating data access platforms like this.

The particulars of how your system will work will depend on a number of factors.  Like for instance, do you want to do synchronous database queries on your UI thread?  Messenger decidedly did not, and so database access was done with async wrappers around CQL procedures.  The docs have no examples of this, largely because making such examples really is beyond the scope of the language itself and depends entirely on what kind of thread model you want.  But it's no accident that CG/SQL as a very simple ABI.  The entire point of this is to make it so that you can call a CQL procedure from pretty much any context with simple arguments.  You don't need to know complex binary layouts.  If there are any "object" types they are pretty much *your* object types and they are opaque to CQL so they mean whatever you want them to mean.  Meta introduced dictionary and list types for instance, you can too.  There are helpers for this if you want them but when such things become pervasive, they materially affect the ABI.  So I wouldn't go crazy with lots of types.

The most flexible type in CG/SQL is the result set and each result set that is created comes with a complete strongly typed API for accessing it. Indeed, pretty much everything in CQL is strongly typed.  It is not a dynamic language, even though the underlying SQLite runtime can be somewhat dynamic (e.g., statements are not really strongly typed and could be composed from strings to create whatever).  Passing around string fragments to create dynamic queries is anathema to how the CQL language works, so you'll find yourself swimming against a very strong current if you try to use dynamic parameters like that.

## Creating Collections If You Want Them

There is no law that says you can't bundle a bunch of things into an array and have a procedure that inserts an array of them.  There is no standard array object mind you, but it's trivial to make one if that is what you need.  There are examples in the runtime itself such as `cql_string_list_create` and `cql_string_list_add_string` and so forth which are used internally by the runtime for an example. Such helpers can be called directly from CQL with declarations like this:

```sql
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

## Writing With CQL

The patterns you use with CQL are not so different than what you might use with say MySQL or SQL Server.  Procedures generally correspond to elementary business operations.  Things like "add this customer", "add this order item" and so forth.  If you invest in some collection types (see above) you can use those in procedures that insert say a bunch of "order items" but this may not be necessary at all.  Accumulating work in the database is a very reasonable option because everything is local.  For instance, in Messenger, when you send a message it is immediately queued to be sent so it's not lost.  There is an API to queue a message which stores the pending message in a task table, in fact there are several for different types of messages.  There are other APIs to read enqueued messages and move them through the process of being sent and acknowledged.  CQL is very good at reading its own data and then further mutating it so the pattern of:
* persist some work and then
* schedule more work to be done asynchronously later
* repeat until fully processed

is very reasonable and easily done.  CQL is very good at calling native helpers to schedule asynchronous work for instance.  One `DECLARE PROC` or `DECLARE FUNCTION` and you're in business.

If you are going to do any non-trivial writing, I highly recommended that you use the [`PROC SAVEPOINT`](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#the-procedure-savepoint-statement) BEGIN`/`END` pattern.  This pattern creates a scope that is automatically rolled back in case of error and nests well.  You don't have to remember to roll back yourself and it will enforce that you use `ROLLBACK RETURN` or `COMMIT RETURN` if you try to do an early out.  All of this will save you bugs.  The creation of this pattern was not an accident.

## Reading With CQL

Probably you're creating a data access layer that is going to be used by something else that is going to be doing some display logic.  Maybe it's viewing customer data or order data or something like that.  It's normal for the view layer to consume result sets and that's why there is a type safe wrapper for each result set type ready to use as part of the code generation.  Normally there is a procedure `foo` that selects some data and then `foo_fetch_results` which enumerates the results and materializes a result set.  The `foo_fetch_results` procedure is what your view layer will consume.

The design theory goes something like this.  Your view layer only consumes result sets and for the most part it shouldn't know or care how they got created.  It can work with a result set for days, weeks, years.  As long as it wants to.  The result set has in it everything the view layer needs to do its job.  Maybe it needs more than one such result set but in aggregate the results do the job.  The view layer should not be doing ad hoc database reads as part of its job.  To do so is problematic because what you read at any given moment may or may not make sense compared to what you have stored in your result sets.  Your view layer should be working with some version of the universe as it existed at some moment.  At some point, probably much sooner than a week or a year and more like a few seconds, or a minute, something interesting will happen like new data will arrive from the network.  When it is inserted, part of the writing layer should create a notification that there has been a change.  At that point, when its convenient, the view layer can refresh its state, switching from one consistent state to the next.  Maybe with a slick animation if it wants to do that.

They view layer might want to wait a bit because maybe a flurry of changes is coming in.  Or it might want to be super eager because its critical to show each change.  That sort of thing is entirely up to you and your needs.



