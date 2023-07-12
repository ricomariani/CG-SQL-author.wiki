This is the Lua codegen for the [Parent Child Result Set](Parent-Child-Result-Set-Example) example.  The `parent_child_join ` and `parent_child_iter_fetch_results` methods really show how the magic works for these things.  The C code is analogous. 

```
require("cqlrt")


-- Generated from code.cql:18

--[[
CREATE PROC create_tables ()
BEGIN
  CREATE TABLE parent_table(
    id INTEGER PRIMARY KEY,
    u TEXT NOT NULL,
    v TEXT NOT NULL
  );
  CREATE TABLE child_table(
    id INTEGER NOT NULL REFERENCES parent_table (id),
    seq INTEGER NOT NULL,
    a INTEGER NOT NULL,
    b INTEGER NOT NULL,
    PRIMARY KEY (id, seq)
  );
END;
--]]

function create_tables(_db_)
  local _rc_ = CQL_OK
  _rc_ = cql_exec(_db_,
    "CREATE TABLE parent_table( id INTEGER PRIMARY KEY, u TEXT NOT NULL, v TEXT NOT NULL )")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = cql_exec(_db_,
    "CREATE TABLE child_table( id INTEGER NOT NULL REFERENCES parent_table (id), seq INTEGER NOT NULL, a INTEGER NOT NULL, b INTEGER NOT NULL, PRIMARY KEY (id, seq) )")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  return _rc_
end

-- Generated from code.cql:23

--[[
CREATE PROC parent (u_ TEXT)
BEGIN
  SELECT *
    FROM parent_table
    WHERE u = u_;
END;
--]]

function parent(_db_, u_)
  local _rc_ = CQL_OK
  local _result_stmt = nil
  _rc_, _result_stmt = cql_prepare(_db_, 
    "SELECT id, u, v FROM parent_table WHERE u = ?")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = cql_multibind(_db_, _result_stmt, "s", u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  if _rc_ == CQL_OK and _result_stmt == nil then _rc_, _result_stmt = cql_no_rows_stmt(_db_) end
  return _rc_, _result_stmt
end

function parent_fetch_results(_db_, u_)
  local result_set = nil
  local _rc_
  _rc_, stmt = parent(_db_, u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_, result_set = cql_fetch_all_rows(stmt, "ISS", { "id", "u", "v" })

::cql_cleanup::
  cql_finalize_stmt(stmt)
  stmt = nil
  return _rc_, result_set
end


-- Generated from code.cql:31

--[[
CREATE PROC children_by_name (u_ TEXT)
BEGIN
  SELECT T1.id, T2.seq, T2.a, T2.b
    FROM parent_table AS T1
    INNER JOIN child_table AS T2 ON T1.id = T2.id
    WHERE u = u_;
END;
--]]

function children_by_name(_db_, u_)
  local _rc_ = CQL_OK
  local _result_stmt = nil
  _rc_, _result_stmt = cql_prepare(_db_, 
    "SELECT T1.id, T2.seq, T2.a, T2.b FROM parent_table AS T1 INNER JOIN child_table AS T2 ON T1.id = T2.id WHERE u = ?")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = cql_multibind(_db_, _result_stmt, "s", u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  if _rc_ == CQL_OK and _result_stmt == nil then _rc_, _result_stmt = cql_no_rows_stmt(_db_) end
  return _rc_, _result_stmt
end

function children_by_name_fetch_results(_db_, u_)
  local result_set = nil
  local _rc_
  _rc_, stmt = children_by_name(_db_, u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_, result_set = cql_fetch_all_rows(stmt, "IIII", { "id", "seq", "a", "b" })

::cql_cleanup::
  cql_finalize_stmt(stmt)
  stmt = nil
  return _rc_, result_set
end


-- Generated from code.cql:38

--[[
CREATE PROC parent_child_join (u_ TEXT)
BEGIN
  DECLARE __result__1 BOOL NOT NULL;
  DECLARE __key__1 CURSOR LIKE children_by_name(id);
  LET __partition__1 := cql_partition_create();
  DECLARE __child_cursor__1 CURSOR FOR CALL children_by_name(u_);
  LOOP FETCH __child_cursor__1
  BEGIN
    FETCH __key__1(id) FROM VALUES(__child_cursor__1.id);
    SET __result__1 := cql_partition_cursor(__partition__1, __key__1, __child_cursor__1);
  END;
  DECLARE __out_cursor__1 CURSOR LIKE (id INTEGER NOT NULL, u TEXT NOT NULL, v TEXT NOT NULL, child1 OBJECT<children_by_name SET> NOT NULL);
  DECLARE __parent__1 CURSOR FOR CALL parent(u_);
  LOOP FETCH __parent__1
  BEGIN
    FETCH __key__1(id) FROM VALUES(__parent__1.id);
    FETCH __out_cursor__1(id, u, v, child1) FROM VALUES(__parent__1.id, __parent__1.u, __parent__1.v, cql_extract_partition(__partition__1, __key__1));
    OUT UNION __out_cursor__1;
  END;
END;
--]]

function parent_child_join_fetch_results(_db_, u_)
  local _rc_ = CQL_OK
  local _rows_ = {}
  local __result__1 = false
  local __key__1 = { _has_row_ = false }
  local __key__1_fields_ = { "id" }
  local __key__1_types_ = "I"
  local __partition__1
  local __child_cursor__1_stmt = nil
  local __child_cursor__1 = { _has_row_ = false }
  local __child_cursor__1_fields_ = { "id", "seq", "a", "b" }
  local __child_cursor__1_types_ = "IIII"
  local __out_cursor__1 = { _has_row_ = false }
  local __out_cursor__1_fields_ = { "id", "u", "v", "child1" }
  local __out_cursor__1_types_ = "ISSO"
  local __parent__1_stmt = nil
  local __parent__1 = { _has_row_ = false }
  local __parent__1_fields_ = { "id", "u", "v" }
  local __parent__1_types_ = "ISS"
  local _tmp_object_0

  __partition__1 = cql_partition_create()
  _rc_, __child_cursor__1_stmt = children_by_name(_db_, u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  while true
  do
    -- step and fetch
    _rc_ = cql_multifetch(__child_cursor__1_stmt, __child_cursor__1, __child_cursor__1_types_, __child_cursor__1_fields_)
    if _rc_ ~= CQL_ROW and _rc_ ~= CQL_DONE then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
    if not __child_cursor__1._has_row_ then break end
    __key__1._has_row_ = true
    __key__1.id = __child_cursor__1.id
    __result__1 = cql_partition_cursor(__partition__1, __key__1, __key__1_types_, __key__1_fields_, __child_cursor__1, __child_cursor__1_types_, __child_cursor__1_fields_)
  end
  _rc_, __parent__1_stmt = parent(_db_, u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  while true
  do
    -- step and fetch
    _rc_ = cql_multifetch(__parent__1_stmt, __parent__1, __parent__1_types_, __parent__1_fields_)
    if _rc_ ~= CQL_ROW and _rc_ ~= CQL_DONE then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
    if not __parent__1._has_row_ then break end
    __key__1._has_row_ = true
    __key__1.id = __parent__1.id
    __out_cursor__1._has_row_ = true
    __out_cursor__1.id = __parent__1.id
    __out_cursor__1.u = __parent__1.u
    __out_cursor__1.v = __parent__1.v
    _tmp_object_0 = cql_extract_partition(__partition__1, __key__1, __key__1_types_, __key__1_fields_)
    __out_cursor__1.child1 = _tmp_object_0
    if __out_cursor__1._has_row_ then
      table.insert(_rows_, cql_clone_row(__out_cursor__1))
    end
  end
  _rc_ = CQL_OK

::cql_cleanup::
  cql_finalize_stmt(__child_cursor__1_stmt)
  __child_cursor__1_stmt = nil
  cql_finalize_stmt(__parent__1_stmt)
  __parent__1_stmt = nil
  return _rc_, _rows_
end

-- Generated from code.cql:43

--[[
CREATE PROC child_id (id_ INTEGER NOT NULL)
BEGIN
  SELECT *
    FROM child_table
    WHERE id = id_;
END;
--]]

function child_id(_db_, id_)
  cql_contract_argument_notnull(id_, 1)

  local _rc_ = CQL_OK
  local _result_stmt = nil
  _rc_, _result_stmt = cql_prepare(_db_, 
    "SELECT id, seq, a, b FROM child_table WHERE id = ?")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = cql_multibind(_db_, _result_stmt, "I", id_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  if _rc_ == CQL_OK and _result_stmt == nil then _rc_, _result_stmt = cql_no_rows_stmt(_db_) end
  return _rc_, _result_stmt
end

function child_id_fetch_results(_db_, id_)
  local result_set = nil
  local _rc_
  _rc_, stmt = child_id(_db_, id_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_, result_set = cql_fetch_all_rows(stmt, "IIII", { "id", "seq", "a", "b" })

::cql_cleanup::
  cql_finalize_stmt(stmt)
  stmt = nil
  return _rc_, result_set
end


-- Generated from code.cql:54

--[[
CREATE PROC parent_child_iter (u_ TEXT)
BEGIN
  DECLARE C CURSOR FOR CALL parent(u_);
  LOOP FETCH C
  BEGIN
    DECLARE result CURSOR LIKE (id INTEGER NOT NULL, u TEXT NOT NULL, v TEXT NOT NULL, ch1 OBJECT<child_id SET>);
    FETCH result(id, u, v, ch1) FROM VALUES(C.id, C.u, C.v, child_id(C.id));
    OUT UNION result;
  END;
END;
--]]

function parent_child_iter_fetch_results(_db_, u_)
  local _rc_ = CQL_OK
  local _rows_ = {}
  local C_stmt = nil
  local C = { _has_row_ = false }
  local C_fields_ = { "id", "u", "v" }
  local C_types_ = "ISS"
  local _tmp_object_0
  local result = { _has_row_ = false }
  local result_fields_ = { "id", "u", "v", "ch1" }
  local result_types_ = "ISSo"

  _rc_, C_stmt = parent(_db_, u_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  while true
  do
    -- step and fetch
    _rc_ = cql_multifetch(C_stmt, C, C_types_, C_fields_)
    if _rc_ ~= CQL_ROW and _rc_ ~= CQL_DONE then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
    if not C._has_row_ then break end
    result._has_row_ = true
    result.id = C.id
    result.u = C.u
    result.v = C.v
    _rc_, _tmp_object_0 = child_id_fetch_results(_db_, C.id)
    if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
    result.ch1 = _tmp_object_0
    if result._has_row_ then
      table.insert(_rows_, cql_clone_row(result))
    end
  end
  _rc_ = CQL_OK

::cql_cleanup::
  cql_finalize_stmt(C_stmt)
  C_stmt = nil
  return _rc_, _rows_
end

-- Generated from code.cql:72

--[[
CREATE PROC insert_data ()
BEGIN
  INSERT INTO parent_table(id, u, v) VALUES(1, 'foo', 'goo'), (2, 'foo', 'stew'), (3, 'you', 'new'), (4, 'who', 'moo');
  INSERT INTO child_table(id, seq, a, b) VALUES(1, 1, 100, 10), (1, 2, 200, 20), (2, 1, 300, 30), (2, 2, 400, 40), (3, 1, 500, 50), (4, 1, 600, 60), (4, 2, 700, 70);
END;
--]]

function insert_data(_db_)
  local _rc_ = CQL_OK
  _rc_ = cql_exec(_db_,
    "INSERT INTO parent_table(id, u, v) VALUES(1, 'foo', 'goo'), (2, 'foo', 'stew'), (3, 'you', 'new'), (4, 'who', 'moo')")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = cql_exec(_db_,
    "INSERT INTO child_table(id, seq, a, b) VALUES(1, 1, 100, 10), (1, 2, 200, 20), (2, 1, 300, 30), (2, 2, 400, 40), (3, 1, 500, 50), (4, 1, 600, 60), (4, 2, 700, 70)")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  return _rc_
end

-- Generated from code.cql:89

--[[
CREATE PROC print_two_selects_method ()
BEGIN
  CALL printf("compute nested result via two selects\n");
  CALL printf("   this has the fewest sql queries and does an in-memory join\n");
  DECLARE C CURSOR FOR CALL parent_child_join('foo');
  LOOP FETCH C
  BEGIN
    CALL printf("id: %d, u:%s, v:%s\n", C.id, C.u, C.v);
    DECLARE D CURSOR FOR C.child1;
    LOOP FETCH D
    BEGIN
      CALL printf("   id:%d seq:%d   a:%d b:%d\n", D.id, D.seq, D.a, D.b);
    END;
  END;
END;
--]]

function print_two_selects_method(_db_)
  local _rc_ = CQL_OK
  local C_result_set_ = nil
  local C_row_num_ = 0
  local C_row_count_ = 0
  local C = { _has_row_ = false }
  local C_fields_ = { "id", "u", "v", "child1" }
  local C_types_ = "ISSO"
  local D_result_set_ = nil
  local D_row_num_ = 0
  local D_row_count_ = 0
  local D = { _has_row_ = false }
  local D_fields_ = { "id", "seq", "a", "b" }
  local D_types_ = "IIII"

  printf("compute nested result via two selects\n")
  printf("   this has the fewest sql queries and does an in-memory join\n")
  _rc_, C_result_set_ = parent_child_join_fetch_results(_db_, "foo")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  C_row_num_ = 0
  C_row_count_ = #(C_result_set_)
  while true
  do
    C_row_num_ = C_row_num_ + 1
    if C_row_num_ <= C_row_count_ then
      C = C_result_set_[C_row_num_]
    else
      C = { _has_row_ = false }
    end
    if not C._has_row_ then break end
    printf("id: %d, u:%s, v:%s\n", C.id, C.u, C.v)
    D_result_set_ = C.child1
    D_row_num_ = 0
    D_row_count_ = #(D_result_set_)
    while true
    do
      D_row_num_ = D_row_num_ + 1
      if D_row_num_ <= D_row_count_ then
        D = D_result_set_[D_row_num_]
      else
        D = { _has_row_ = false }
      end
      if not D._has_row_ then break end
      printf("   id:%d seq:%d   a:%d b:%d\n", D.id, D.seq, D.a, D.b)
    end
  end
  _rc_ = CQL_OK

::cql_cleanup::
  return _rc_
end

-- Generated from code.cql:106

--[[
CREATE PROC print_iteration_method ()
BEGIN
  CALL printf("\ncompute nested result via iteration\n");
  CALL printf("   this can be better if the number of rows is small or the join is expensive\n");
  DECLARE C CURSOR FOR CALL parent_child_iter('foo');
  LOOP FETCH C
  BEGIN
    CALL printf("id: %d, u:%s, v:%s\n", C.id, C.u, C.v);
    DECLARE D CURSOR FOR C.ch1;
    LOOP FETCH D
    BEGIN
      CALL printf("   id:%d seq:%d   a:%d b:%d\n", D.id, D.seq, D.a, D.b);
    END;
  END;
END;
--]]

function print_iteration_method(_db_)
  local _rc_ = CQL_OK
  local C_result_set_ = nil
  local C_row_num_ = 0
  local C_row_count_ = 0
  local C = { _has_row_ = false }
  local C_fields_ = { "id", "u", "v", "ch1" }
  local C_types_ = "ISSo"
  local D_result_set_ = nil
  local D_row_num_ = 0
  local D_row_count_ = 0
  local D = { _has_row_ = false }
  local D_fields_ = { "id", "seq", "a", "b" }
  local D_types_ = "IIII"

  printf("\ncompute nested result via iteration\n")
  printf("   this can be better if the number of rows is small or the join is expensive\n")
  _rc_, C_result_set_ = parent_child_iter_fetch_results(_db_, "foo")
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  C_row_num_ = 0
  C_row_count_ = #(C_result_set_)
  while true
  do
    C_row_num_ = C_row_num_ + 1
    if C_row_num_ <= C_row_count_ then
      C = C_result_set_[C_row_num_]
    else
      C = { _has_row_ = false }
    end
    if not C._has_row_ then break end
    printf("id: %d, u:%s, v:%s\n", C.id, C.u, C.v)
    D_result_set_ = C.ch1
    D_row_num_ = 0
    D_row_count_ = #(D_result_set_)
    while true
    do
      D_row_num_ = D_row_num_ + 1
      if D_row_num_ <= D_row_count_ then
        D = D_result_set_[D_row_num_]
      else
        D = { _has_row_ = false }
      end
      if not D._has_row_ then break end
      printf("   id:%d seq:%d   a:%d b:%d\n", D.id, D.seq, D.a, D.b)
    end
  end
  _rc_ = CQL_OK

::cql_cleanup::
  return _rc_
end

-- Generated from code.cql:115

--[[
CREATE PROC go ()
BEGIN
  CALL create_tables();
  CALL insert_data();
  CALL print_two_selects_method();
  CALL print_iteration_method();
END;
--]]

function go(_db_)
  local _rc_ = CQL_OK
  _rc_ = create_tables(_db_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = insert_data(_db_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = print_two_selects_method(_db_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = print_iteration_method(_db_)
  if _rc_ ~= CQL_OK then cql_error_trace(_rc_, _db_); goto cql_cleanup; end
  _rc_ = CQL_OK

::cql_cleanup::
  return _rc_
end

function printf(...) io.write(cql_printf(...)) end
go(sqlite3.open_memory())
```