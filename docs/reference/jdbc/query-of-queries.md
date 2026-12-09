---
title: Query of queries
description: Run SQL over in-memory queries with dbtype query.
icon: phosphor-duotone:table
---

Query of queries (QoQ) runs SQL over queries you already have, with no database. Pass `dbtype: "query"`. It needs a build with the `qoq` feature; see [source builds](../../getting-started/building-matchbox.md#cargo-features).

```boxlang
people = queryNew( "id,name", "integer,varchar", [ { id: 1, name: "Ann" }, { id: 2, name: "Bob" } ] );
named = queryExecute( "SELECT id FROM people WHERE name = ?", [ "Bob" ], { dbtype: "query" } );
```

The table names are queries found by name in the running program.

## What is supported

- `SELECT *` and `alias.*`, joins, `DISTINCT`, `UNION`, `GROUP BY`, `HAVING`, `ORDER BY` and `LIMIT`.
- `WHERE` with `IN` (lists and subqueries), `BETWEEN`, `LIKE`, `IS NULL`, `NOT` forms and `CASE`.
- Subqueries in `FROM` and `IN`, bind parameters and `||` concatenation.
- The aggregates `count`, `sum`, `avg`, `min`, `max`, `group_concat` and `string_agg`.
- The functions `abs`, `ceiling`, `floor`, `sqrt`, `exp`, `power`, `mod`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `lower`, `upper`, `lcase`, `ucase`, `trim`, `ltrim`, `rtrim`, `length`, `left`, `right`, `concat`, `coalesce` and `isnull`.

A scalar subquery in `WHERE` and `LIMIT ... OFFSET` run in MatchBox where BoxLang reports an error; code that runs on BoxLang runs the same. A statement error is an `Application` exception. `timeout`, `username` and `password` are ignored. `result.recordCount` is 0 for a query of queries, as in BoxLang; the query itself has the real count.
