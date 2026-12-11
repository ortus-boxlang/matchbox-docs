---
title: JDBC and databases
description: Datasources, queries, transactions and query of queries in MatchBox, laid out like the BoxLang JDBC guide.
icon: phosphor-duotone:database
---

MatchBox runs the same database code as BoxLang. A datasource definition, a `queryExecute()` call or a `transaction { }` block that works on the JVM works here, with the same results, result details, events and error types. This section follows the layout of BoxLang's [JDBC and Databases](https://boxlang.ortusbooks.com/boxlang-framework/jdbc) guide, one page for each of its topics.

There is no JDBC in MatchBox. Five drivers are built in (SQLite, PostgreSQL, MySQL, MariaDB and SQL Server), so no module is needed for any of them. Database functions are available in native builds with datasource support, not in the browser playground.

| Page | What it covers |
| --- | --- |
| [Datasources](datasources.md) | Drivers, settings, and the three ways to define a datasource. |
| [Querying](querying.md) | `queryExecute()`, its options, return types, the `result` details, caching, transformers and errors. |
| [Transactions](transactions.md) | `transaction { }`, commit, rollback, savepoints and isolation. |
| [Database information](db-info.md) | `bx:dbInfo`: tables, columns, indexes, keys, procedures and versions. |
| [Query of queries](query-of-queries.md) | SQL over in-memory queries. |
| [Events](events.md) | The query and transaction events, and the objects they pass. |

## Built-in functions

| Function | Purpose |
| --- | --- |
| `queryExecute()` | Run SQL, or a query of queries. |
| `isInTransaction()` | Whether a transaction block is open. |
| `transactionCommit()` | Commit the open transaction. |
| `transactionRollback()` | Roll the transaction back, or back to a savepoint. |
| `transactionSetSavepoint()` | Set a savepoint. |
| `transactionReleaseSavepoint()` | Release a savepoint. |

The components are `bx:query` with `bx:queryParam` (see [querying](querying.md#the-bxquery-component)), `bx:transaction` and `bx:dbInfo`. `bx:storedProc` is not in MatchBox; see [differences from BoxLang](../../differences-from-boxlang.md).

## Quick start

```boxlang
datasourceRegister( "main", { driver: "sqlite", database: "app.db" } );

people = queryExecute( "SELECT id, name FROM people WHERE name = ?", [ "Ann" ], { datasource: "main" } );

transaction datasource="main" {
    queryExecute( "UPDATE accounts SET balance = balance - 100 WHERE id = 1", [], { datasource: "main" } );
    queryExecute( "UPDATE accounts SET balance = balance + 100 WHERE id = 2", [], { datasource: "main" } );
}
```

The example assumes the database has `people` and `accounts` tables. Always pass values as query parameters and never join user input into SQL.
