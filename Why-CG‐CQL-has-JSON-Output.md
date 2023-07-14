The [`--rt json`](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-13-json-output) feature of the compiler is kind of a peculiar thing and it's worth an explanation. It turned out to be a lot more flexible and useful than its original purpose and indeed it replaced `--rt java` and `--rt objc` (both gone now, see [`cqlrt_cf`](https://github.com/ricomariani/CG-SQL-author/blob/main/sources/cqlrt_cf) and [`java_demo`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/java_demo)) and provided many other useful output modes such as those provided by [`cqljson/cqljson.py`](https://github.com/ricomariani/CG-SQL-author/blob/main/sources/cqljson/cqljson.py).

## Original Purpose

As CG-SQL gained popularity inside of Meta, various teams started to use it.  But there were some teams that were not especially interested in creating general purpose stored procedures.  They had existing systems that allowed them to specify queries with some notation and generate result sets for them automatically.  This could be Java code for Android or something else.  What those teams were looking for was:

1. The ability to read in a schema in standard format and check it for errors
2. The ability to specify a set of select/insert/update/delete (generally any DML) statements with flexible syntax and arguments

You can broadly view #2 above as the ability to individual bound SQL statements, which in the parlance of the CQL language is basically a stored procedure, optionally with arguments, that has exactly one SQL statement in it.  This basically gives you something like a named statement.

Now in order to invoke such a statement you need to know:

* what kind of statement is it (insert/update/delete/select)
* what are the arguments (if any)
  * and what are their types
* what are the result columns (if any)
  * and what are their types

And you pretty much need nothing else, the body of the statement is mostly irrelevant, you just flow the SQL statements through whatever they may be under the assumption that by the time CQL has processed it, they are known to be valid.  Now if you look at the [procedures](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#procedures) section of the JSON output you can see that there is a section for each kind of statement, and whenever a procedure conforms to the guideline of "it's just one statement" it goes into the appropriate section.

With this information it is possible to create (e.g.) Java code that prepares and binds the statement in the procedure and then reads the results; a tool was built to do exactly that.  And having created code in this way, it did not matter how complicated the statement was, the tool only needs to bind the arguments.  There could be 20 joins or none, there could be recursive `with` clauses or not, none of it matters.  This was a great relief from the bespoke solution that existed and provided a ton of additional flexibility and correctness checking.  And it did not use any CQL code generation at all.  Just validation and the JSON output.

## Miscellaneous Attributes

The general syntax for `@attribute(etc.)` was added to the CQL language around this same time because there was some additional information that was desired for the output of the codegen tool mentioned above.  For instance, you might want to specify the class name for the generated code in Java, or the package name.  In general, a post-processing tool might need some meta-information to do its job.  At the same time, we were adding attributes to support testing and code generation for test cases; those outputs also required a flexible description of the desired test cases.  So miscellaneous attributes were added to the language and found their way into the JSON output.  

Because of the recursive nature of attribute values, they can represent basically any data structure.  It was immediately clear that they could hold an arbitrary LISP program at minimum, so there is no limit to what they can reasonably express, assuming you're willing to type a big enough attribute.  But most attributes were pretty simple, a couple of arrays maybe.  The [autotest](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#autotest-attributes) attributes are probably the most complicated that have ever been needed.

Having done all this, the situation is that now, in general, whatever you might need to attach to CQL language elements to facilitate any codegen you might need, you can accomplish it with attributes.  Usually pretty conveniently.  All of the autotest logic for instance could be removed from the compiler proper (just like the `--rt objc` and `--rt java` were) and be replaced with a python post-pass.  And indeed, if you want different test features you can do exactly that.  In fact, if you want pretty much any other codegen that only requires knowledge of function prototypes and simple bodies, you can do that codegen from the JSON.  The more powerful AST driven codegen is only needed when you need to inspect the body of procedures and generate control flow or something like that.  Even the schema upgrader codegen [`--rt schema_upgrade`](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-10-schema-management-features) could be done using only the JSON.

## Schema detail in the JSON

While the initial application of the JSON didn't actually require any SQL schema information, only procedure information, it was nevertheless included from the outset because it was clear that there would be customers for such a thing.  The first such customer was a set of powerful schema validations that were peculiar to our application and its deployment practices.  We did not wish to burden the compiler with a bunch of errors that were only relevant to particular Meta products so the JSON was an easy way to, as a post pass, add whatever validations we wanted while providing direct and immediate feedback to authors.  We could add any kinds of rules, from naming conventions, to layering enforcement.  And any other user could too.  And indeed many rules just would make no sense for other customers, even with Meta the rules for any given build were often different.

However, the schema details ended up being useful for all kinds of things.  You could do analysis, you could find things that looked like they should be foreign keys but weren't, you could make useful diagrams.  A bunch of these things found their way into [`cqljson/cqljson.py`](https://github.com/ricomariani/CG-SQL-author/blob/main/sources/cqljson/cqljson.py).

## Conclusion

My biggest regret about the JSON output was that I didn't do it sooner.  We could have avoided expensive rewrites of the Java and Objective C code paths and had useful diagrams far sooner.  The whole thing took less than 20 hours to do and easily paid for itself hundreds of times over.

As an output format, it enables a variety of code-generation options without putting a maintenance burden on the compiler proper and by adding attributes to CQL code you can easily use SQL schema plus attributes to drive all kinds of output formats that you might want.  Even if you never actually materialize the schema as actual SQL.  You could, for instance, just create some typescript binding to a graphql data store using nothing but schema and attributes.  This would be not all that different than the original application that drove the creation of the JSON format in the first place.

As a CI integration point, the JSON output is invaluable.