This example is illustrating a lot of things.  It's trying to build a fairly complex result set and it's using some of the more powerful patterns in shared fragments to create variations on this theme.  It's also showing how to use call with (*) args for easy argument forwarding through your helpers and a few other things to boot.

```sql
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

@echo c, "#undef cql_error_trace\n";
@echo c, "#define cql_error_trace() fprintf(stderr, \"SQL Failure %d %s: %s %d\\n\", _rc_, sqlite3_errmsg(_db_), __FILE__, __LINE__)\n";

DECLARE PROC printf NO CHECK;

proc make_schema()
begin
  create table users(
    id integer primary key,
    firstName text not null,
    lastName text not null,
    dob integer not null
  );

  insert into users values
    (1, "Alice", "Adams", 1987),
    (2, "Betty", "Brunswick", 1980),
    (3, "Crystal", "Carter", 1993),
    (4, "Denise", "Daring", 2004);

  create table user_tags(
    id integer not null references users(id),
    tag text not null
  );

  insert into user_tags values
    (1, "Tall"),
    (1, "Leader"),
    (2, "Short"),
    (2, "Follower"),
    (3, "Clever"),
    (3, "Patient"),
    (4, "Dedicated"),
    (4, "Sweet");

  create table friends(
    id integer not null references users(id),
    friendId integer not null references users(id)
  );

  insert into friends values
    (1, 2),
    (2, 1),
    (3, 4),
    (4, 3),
    (1, 3),
    (3, 1),
    (2, 4),
    (4, 2);

  create table games(
    gameId integer primary key,
    name text not null
  );

  insert into games values
    (1, "Halo"),
    (2, "Fallout");

  create table game_tags(
    gameId integer references games(gameId),
    tag text
  );

  insert into game_tags values
    (1, "FPS"),
    (1, "Scifi"),
    (2, "RPG"),
    (2, "Dystopian");

  create table gameplayers(
    userId integer references users(id),
    gameId integer references games(gameId)
  );

  insert into gameplayers values
    (1, 1),
    (1, 2),
    (2, 1),
    (2, 2),
    (3, 1),
    (4, 2);
end;

[[shared_fragment]]
proc MainUser(userId_ long not null)
begin
  select U.* from users U where U.id = userId_;
end;

[[shared_fragment]]
proc UserTags(showTags_ bool not null)
begin
  if showTags_ then
    -- with user tags
    with source(*) like users
    select u.*, group_concat(ut.tag) tags
    from source u
    join user_tags ut on u.id = ut.id
    group by u.id;
  else
    -- without user tags
    with source(*) like users
    select u.*, cast(NULL as TEXT) tags from source u;
  end if;
end;

-- this creates the shape of the arguments for everything else
proc UserInfo(userId_ long not null, showTags_ bool not null, showFriends_ bool not null)
begin
   with
    -- when you call with * it means "pass along whatever args or locals of mine that it needs"
     (call MainUser(*)),
     UT(*) as (call UserTags(*) using MainUser as source)
   select * from UT;
end;

[[shared_fragment]]
proc UserFriendsOrEnemies(like UserInfo arguments)
begin
  if showFriends_ then
    -- in friend list
    select u.*
    from users u
    where u.id in (select friendId from friends f where f.id = userId_);
  else
    -- not in friend list
    select u.*
    from users u
    where u.id not in (select friendId from friends f where f.id = userId_) and u.id != userId_;
  end if;
end;

proc GameInfo(like UserInfo arguments)
begin
  with
    F(*) as (call UserFriendsOrEnemies(*))
  select
    gp.gameId,
    g.name as gameName,
    userId_ as id,
    f.id as friendId,
    group_concat(gt.tag) as gameTags
    from F
    join gameplayers gp on gp.userId = userId_
    join games g on gp.gameId = g.gameId
    join game_tags gt on g.gameId = gt.gameId
    where exists(select * from gameplayers gp2 where gp2.userId = f.id)
    group by g.gameId;
end;


proc FriendInfo(like UserInfo arguments)
begin
  with
    UF(*) as (call UserFriendsOrEnemies(*)),
    UFT(*) as (call UserTags(*) using UF as source)
  select
    userId_ as id,
    UFT.id as friendId,
    UFT.firstName as friendFirstName, 
    UFT.lastName as friendLastName, 
    UFT.tags as friendTags
    from UFT;
end;

proc FriendsInfoJoin(like UserInfo arguments)
begin
  out union call FriendInfo(*) join call GameInfo(*) using (id, friendId);
end;

proc parent_child_query_version(like UserInfo arguments)
begin
   out union call UserInfo(*) join call FriendsInfoJoin(*) using (id);
end;

proc print_parent_child_query_version(like UserInfo arguments)
begin
  cursor E for call parent_child_query_version(*);
  loop fetch E
  begin
    let result := cql_cursor_format(E);
    call printf("> %s\n", (select(replace(result, "|", "\n  "))));
    cursor F for E.child1;
    loop fetch F
    begin
      call printf("  %s\n", cql_cursor_format(F));
      cursor G for F.child1;
      loop fetch G
      begin
        call printf("    %s\n", cql_cursor_format(G));
      end;
    end;
  end;
end;

proc go()
begin
  call make_schema();

proc go()
begin
  call make_schema();

  -- my test cases as data :D
  declare C cursor for 
   with args(userId_, showTags_, showFriends_, description_) as (
    values
    (1, true, true, "normal mode"),
    (2, false, true, "no user tags"),
    (1, false, false, "enemies mode")
   )
   select * from args;

  loop fetch C
  begin
    call printf("\n  %s\n\n", C.description_);

    -- pull out the columns from the cursor that match
    call print_parent_child_query_version(from C like UserInfo arguments);
  end;
end;
```

The output is:

```
../out/cql ready
CQL Mini App Thingy

  normal mode

> id:1
  firstName:Alice
  lastName:Adams
  dob:1987
  tags:Tall,Leader
  child1:
  id:1|friendId:2|friendFirstName:Betty|friendLastName:Brunswick|friendTags:Short,Follower|child1:
    gameId:1|gameName:Halo|id:1|friendId:2|gameTags:FPS,Scifi,FPS,Scifi
    gameId:2|gameName:Fallout|id:1|friendId:2|gameTags:Dystopian,RPG,Dystopian,RPG
  id:1|friendId:3|friendFirstName:Crystal|friendLastName:Carter|friendTags:Clever,Patient|child1:

  no user tags

> id:2
  firstName:Betty
  lastName:Brunswick
  dob:1980
  tags:null
  child1:
  id:2|friendId:1|friendFirstName:Alice|friendLastName:Adams|friendTags:null|child1:
    gameId:1|gameName:Halo|id:2|friendId:1|gameTags:FPS,Scifi,FPS,Scifi
    gameId:2|gameName:Fallout|id:2|friendId:1|gameTags:Dystopian,RPG,Dystopian,RPG
  id:2|friendId:4|friendFirstName:Denise|friendLastName:Daring|friendTags:null|child1:

  enemies mode

> id:1
  firstName:Alice
  lastName:Adams
  dob:1987
  tags:null
  child1:
  id:1|friendId:4|friendFirstName:Denise|friendLastName:Daring|friendTags:null|child1:
    gameId:1|gameName:Halo|id:1|friendId:4|gameTags:FPS,Scifi
    gameId:2|gameName:Fallout|id:1|friendId:4|gameTags:Dystopian,RPG
```