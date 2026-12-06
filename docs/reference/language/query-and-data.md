---
title: Queries and data
description: Work with query objects and run SQL against configured datasources.
icon: phosphor-duotone:database
---

A query is a table of rows and named columns. You can build one in memory or obtain one from a database.

Database functions are available in native builds with datasource support, not in the browser playground.

## In-memory queries

```boxlang
people = queryNew(
    "id,name",
    "integer,varchar",
    [ [ 1, "Ann" ], [ 2, "Bob" ] ]
);

println( people.recordCount );
println( people.name[ 2 ] );

for ( person in people ) {
    println( person.id & ":" & person.name );
}
```

```text
2
Bob
1:Ann
2:Bob
```

Functions such as `queryAddRow`, `queryGetCell`, `querySetCell` and `queryColumnData` let you work with rows and columns directly. Query indexes start at 1.

## Datasources

Register a datasource, then pass its name to `queryExecute`. MatchBox has five drivers built in, so no module is needed for any of them.

| `driver` | Database | Default port | Notes |
| --- | --- | --- | --- |
| `sqlite` | SQLite | none | `database` is a file, `:memory:` (private) or `memory:name` (shared by every connection). |
| `postgresql` | PostgreSQL | 5432 | |
| `mysql` | MySQL | 3306 | `protocol` (`loadbalance`, `replication`) is refused: client side balancing needs the JDBC driver. |
| `mariadb` | MariaDB | 3306 | `protocol` (`failover`, `loadbalance`, `replication`, `sequential`) is refused, as above. |
| `mssql` | Microsoft SQL Server | 1433 | `instanceName` selects a named instance, and the port is then optional. `trustServerCertificate` defaults to `true`. |

The settings are `driver`, `host` (default `localhost`), `port`, `database` (required), `username`, `password` and `maxConnections` (default 10). They and their defaults and error messages are those of the [Ortus database modules](https://github.com/ortus-boxlang), so one datasource definition works on BoxLang and on MatchBox. MatchBox has no JDBC, so `custom` URL parameters are ignored.

```boxlang
datasourceRegister( "main", {
    driver: "sqlite",
    database: "app.db"
} );

people = queryExecute(
    "select id, name from people where id = ?",
    [ 1 ],
    { datasource: "main" }
);
```

The example assumes the database has a `people` table. Use query parameters rather than joining user input into SQL.

A datasource can also be declared in an `Application.bx`, as on BoxLang, and is registered while the application runs:

```boxlang
class {
    this.name = "myapp";
    this.datasources = {
        main : { driver: "mariadb", host: "db.internal", database: "app", username: "app", password: "secret" }
    };
}
```

Or in [`matchbox.toml`](../configuration.md#matchboxtoml). A binary column (`BLOB`, `BYTEA`, `VARBINARY`) reads as `null` in a query result, because a script has no byte value for it yet. The cache's `JDBCStore` stores its entries in one and is not affected.

## Transactions and query of queries

Use `transactionBegin`, `transactionCommit` and `transactionRollback` to group database changes.

Query of queries runs SQL over in-memory query data using `dbtype: "query"`; it requires a build with the `qoq` feature. See [source builds](../../getting-started/building-matchbox.md#cargo-features) for custom runtime features and the [query function reference](../functions/queries-and-datasources.md) for available functions.
