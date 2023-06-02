## 6/2/2023 Update

* I've been working here and there on a variety of things to get the documents working again, most importantly the internal links.  
  * There were many references to the cgsql.dev website version of the documents and I had to repair all of those.  
  * This is going to be a bit of an ongoing process for a while.  
  * The railroad diagram pipeline needed work as well to host it all on github but I think I've got that working as well.
  * There is (obviously) a wiki now

* @timch326 has been pretty active:
  * he reported https://github.com/ricomariani/CG-SQL-author/issues/2 which required several fixes in the query plan output.  Nothing too shocking but this area is bound to have more issues, it's simply not tested nearly as heavily as the other areas of the project are
  * he gave us https://github.com/ricomariani/CG-SQL-author/pull/1 which removed the deprecated classic fragments (saving me a ton of work, thank you)
  * he gave us https://github.com/ricomariani/CG-SQL-author/pull/3 which fixed additional query plan generation problems
  * we might get a little more love in this area, Tim indicted he knows a few other issues of this ilk we can fix

* I've cleaned up the query plan JSON output and make a grammar for it like the other JSON output
  * see [query plan output](https://ricomariani.github.io/CG-SQL-author/diagrams/query_plan_railroad_diagram.html)

* I've enabled the backed tables tests in the lua output, [26f9aeb5bd0377308f997739aa52f510f7f5cc80](https://github.com/ricomariani/CG-SQL-author/commit/26f9aeb5bd0377308f997739aa52f510f7f5cc80)



