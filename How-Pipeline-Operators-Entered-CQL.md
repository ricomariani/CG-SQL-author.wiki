The short story is that the ':' operator was stolen from Lua and the feature grew from there.

In Lua anything that is an "object" is actually a dictionary.  There are only dictionaries and primitives.  Even arrays are dictionaries, they just happen to have keys that are 1, 2, 3, etc. and yes they are 1-based.  Don't even get me started.

In lua you can write:

```lua
  y = x.bar
```
Which is actually the same as the more "honest"

```lua
  y = x["bar"]
```
Javascript is the same way really.  But anyway fair enough.

Ok so if you write:

```lua
  y = x.bar(args);
```

That's again

```lua
  y = x["bar"](args);
```

So this lets you add functions to an object.

Lua has a different operator which is very simple and gives you "methods".  It works like this:

```lua
  y = x:bar(args)
```

This is the same as

```lua
y = x.bar(x, args)
```

It's just sugar.  It basically means use the left object like it was self.  When you implement bar the first argument is your "self" pointer.  Note that you can call it whatever you want, it's still just an argument.  There is no new name scope or anything like that.

So how do you get classes in Lua?  Well, they have one more simple
feature.  Every table/dictionary gets a metatable, the metatable
can define certain things.  The most important is the `__index`
property

```lua
setmetatable(x,{__index={b=7, c=5}})
```

What this means is that if you try to do `x.b` and there is no `b`, try to get the `b` from the `__index` dictionary of the metatable.  So it's like the place to put default values.  It can be shared, lots of tables can have the same metatable.

So... now suppose I put some functions in the meta table.  Like `member1` and `member2`.

Now I can make an instance of a  "class" by setting the metatable...

```lua
  classFoo = {
    __index= {
        member1 = some_function,
        member2 = some_other_function
    }
  }

  setmetatable(x, classFoo)

  x:member1(a,b,c)
```

The above is going to become


```lua
x["member1"](x, a, b, c)

-- really it will be because member1 won't be in x.
x.__index["member1"](x, a, b, c)
```

In CQL I borrowed this from Lua:

instead of

```sql
select date(ifnull(cast(foo.x as real), 0), '+1 day') as F;
select foo.x ~real~ : ifnull(0) : date('+1 day');
```

This is just *notation*, it's immediately converted into the first form.

But I decided to run with this a little bit.  In CQL you can qualify
even primitive types with a name so that they are not miscible. For
instance `real<meters>` is not the same as `real<joules>`.  They both
compile to a `double` but they are distinct.  The name is arbitrary.
You can also have `int<job_id>` or whatever.

So, now suppose you have written something like this:

```
proc job_stop(job int<job_id> not null)
begin
  ...
end;
```

You could certainly write:

```sql
  let job := get_job_from_somewhere();
  call job_stop(job);
```

But that's not very exciting... We'd like to write:

```sql
  let job := get_job_from_somewhere();
  job:stop();
```

So I made this annotation system that lets you do this:

```sql
@op int<job_id> : call stop as job_stop;
```

This says that a call to an `int<job_id>` with `:stop` should be rewritten to `stop_job`.

It turns out `()` is optional if there are no arguments so

```sql
  job:stop;
```

Is just as good.

But why stop there.  We'd like to be able to do

```sql
  let job := get_job_from_somewhere();
  printf("%s\n", job.name);
```

```sql
@op int<job> : get name as job_get_name;
```

```sql
  let job := get_job_from_somewhere();
  printf("%s\n", job_get_name(job));
```

How about:

```
@op int<job> : get pri as job_get_pri;
@op int<job> : set pri as job_set_pri;
```

Now

```
 job.pri += 1;
```

Becomes

```
 job_set_pri(job, job_get_pri(job) + 1);
```

You can override `.`, `:`, `[]`, `->`, `<<`, `>>`, and `||` like this.

These have different order of operations so with no parentheses you can use different builders and operators to, for instance, make an XML document out of nodes and values... There's no real cost to this -- it's just rewriting operators as functions.  CQL used to have a bunch of implicit rules for how to do the rewrite but I found that even I couldn't remember them so I added `@op`.

After I did this I went back and added useful operators for various of the builtin runtime stuff like dictionaries and such.  The beauty of it is that any existing function can be used this way as long as the first argument matches.

With all this in place, this kind of thing becomes very doable.  And since `@op` can be changed at any point you can use notation in various ways.

```sql
-- this is very doable
var list := list_builder() -> 1 -> 2 -> 5 -> 7 :to_list;
```