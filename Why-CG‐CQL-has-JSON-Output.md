The [`--rt json`](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#chapter-13-json-output) feature of the compiler is kind of a peculiar thing and it's worth an explanation. It turned out to a lot more flexible and useful than its original purpose and indeed it replaced `--rt java` and `--rt objc` (both gone now, see [`cqlrt_cf`](https://github.com/ricomariani/CG-SQL-author/blob/main/sources/cqlrtcf) and [`java_demo`](https://github.com/ricomariani/CG-SQL-author/tree/main/sources/java_demo)) and provided many other useful output modes such as those provided by [`cqljson/cqljson.py`](https://github.com/ricomariani/CG-SQL-author/blob/main/sources/cqljson/cqljson.py).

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

And you pretty much need nothing else, the body of the statement is mostly irrelevant, you just flow it through whatever it may be under the assumption that by the time CQL has processed it, it's known to be valid.  Now if you look at the [procedures](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#procedures) section of the JSON output you can see that there is a section for each kind of statement and whenever a procedure conforms to this guideline of "it's just one statement" it goes into the appropriate section.

