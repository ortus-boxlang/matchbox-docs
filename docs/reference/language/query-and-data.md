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

### Reading a column

`query.column` is the value in the current row, as in BoxLang. A query is on its first row until a `for` loop walks it, and the loop moves `currentRow` and puts it back when it ends. Put `[ n ]` after the column to read row `n`. An assignment writes the same cell.

```boxlang
people = queryNew( "id,name", "integer,varchar", [ [ 1, "Ann" ], [ 2, "Bob" ] ] );

println( people.name );          // Ann
println( people.name[ 2 ] );     // Bob
people.name[ 2 ] = "Rob";

for ( person in people ) {
    println( people.currentRow & ":" & people.name );
}
```

```text
Ann
Bob
1:Ann
2:Rob
```

Inside a loop, read columns as `query.column`; BoxLang's shortcut of using the bare column name (`name` for `query.name`) is not available. A row the query does not have reads as an empty string. To get a whole column as an array, use `queryColumnData( people, "name" )` or `people.columnData( "name" )`. `people.columnList`, `people.columnArray` and `people.toArray()` give the column names and the rows as structs.

## Datasources

Register a datasource, then pass its name to `queryExecute`. MatchBox has five drivers built in, so no module is needed for any of them.

| `driver` | Database | Default port | Notes |
| --- | --- | --- | --- |
| `sqlite` | SQLite | none | `database` is a file, `:memory:` (private) or `memory:name` (shared by every connection). |
| `postgresql` | PostgreSQL | 5432 | |
| `mysql` | MySQL | 3306 | `protocol` (`loadbalance`, `replication`) is refused: client side balancing needs the JDBC driver. |
| `mariadb` | MariaDB | 3306 | `protocol` (`failover`, `loadbalance`, `replication`, `sequential`) is refused, as above. |
| `mssql` | Microsoft SQL Server | 1433 | `instanceName` selects a named instance, and the port is then optional. `trustServerCertificate` defaults to `true`. |

The settings are `driver`, `host` (default `localhost`), `port`, `database` (required), `username`, `password` and `maxConnections` (default 10). They match the database modules of BoxLang on the JVM (same names, defaults and error messages), so one datasource definition works on BoxLang and on MatchBox. MatchBox has no JDBC, so `custom` URL parameters are ignored.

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

### Options

The third argument of `queryExecute` takes the options of BoxLang's [queryExecute](https://boxlang.ortusbooks.com/boxlang-language/reference/built-in-functions/jdbc/queryexecute).

| Option | Meaning |
| --- | --- |
| `datasource` | Datasource name. |
| `dbtype` | `"query"` runs query of queries. |
| `returnType` | `query` (default), `array` (an array of row structs) or `struct` (a struct keyed by `columnKey`, each key holding an array of rows). |
| `columnKey` | Column that keys a `struct` result. Required for it. |
| `maxRows` | Most rows to return. Zero or less means all. |
| `result` | Name of a variable that receives the result details (`sql`, `sqlParameters`, `recordCount`, `executionTime`, `cached`). |
| `transformer` | A function, or a class with `transform( query, metadata )`, that turns the query into the return value. It replaces `returnType`. |
| `cache`, `cacheKey`, `cacheTimeout`, `cacheProvider`, `cacheLastAccessTimeout` | Cache the result. |

`timeout`, `fetchSize`, `username` and `password` are accepted for compatibility and have no effect: MatchBox has no JDBC connection to tune or to authenticate again. A transformer registered by name in `this.queryTransformers` is not available yet.

### Events

`queryExecute` announces the query [interception points](https://boxlang.ortusbooks.com/boxlang-framework/interceptors/core-interception-points/query-invocations) of BoxLang. Register a listener with `boxRegisterInterceptor( function( data ) { ... }, [ "preQueryExecute" ] )`.

| Event | Data | When |
| --- | --- | --- |
| `onQueryBuild` | `sql`, `bindings`, `options` | Before the statement is prepared. A listener can set `data.sql`. |
| `preQueryExecute` | `sql`, `bindings`, `dbtype` | Just before it runs. |
| `postQueryExecute` | `sql`, `bindings`, `data`, `result`, `executionTime` | After it ran. `data` is the query. |
| `onQueryExecuteError` | `exception`, `executionTime` | When it failed. The error is then thrown: `Application` for the statement, `database` for a parameter that cannot be bound. |

`context`, `pendingQuery` and `executedQuery` are empty structs in the data, because MatchBox has no JVM objects to hand over.

## Transactions and query of queries

Use `transactionBegin`, `transactionCommit` and `transactionRollback` to group database changes.

Query of queries runs SQL over in-memory query data using `dbtype: "query"`; it requires a build with the `qoq` feature. See [source builds](../../getting-started/building-matchbox.md#cargo-features) for custom runtime features and the [query function reference](../functions/queries-and-datasources.md) for available functions.
