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

Inside a `for` loop over a query a bare name is a column of the current row too (`name` for `people.name`), as are `currentRow`, `recordCount` and `columnList`. A row the query does not have reads as an empty string. To get a whole column as an array, use `queryColumnData( people, "name" )` or `people.columnData( "name" )`, or put the bracket form first in an array function: `arrayLen( people[ "name" ] )`. `people.columnList` and `people.columnArray` give the column names, `people.toArray()` the rows as arrays and `people.toArrayOfStructs()` as structs.

### Query functions as members

The functional members of a query run the query functions: `people.filter( fn )`, `map`, `reduce`, `each`, `some`, `every`, `none` and `sort( comparator )`, next to `slice`, `reverse`, `addRow`, `deleteRow`, `isEmpty` and the others. `len( people )` and `arrayLen( people )` are the row count.

`jsonSerialize( people )` writes an array of row structs. `jsonSerialize( people, "row" )` writes `{ "columns": [...], "data": [[...]] }` and `"column"` writes `rowCount`, `columns` and a `data` struct of columns.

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

`timeout`, `fetchSize`, `username` and `password` are accepted for compatibility and have no effect: MatchBox has no JDBC connection to tune or to authenticate again.

An `Application.bx` can set defaults for the options of every call in `this.queryOptions`, and name transformers in `this.queryTransformers`; a call's own options win.

```boxlang
class {
    this.name = "myapp";
    this.queryOptions = { returnType: "array" };
    this.queryTransformers = { ids : ( query, meta ) => queryColumnData( query, "id" ) };
}
```

Then `queryExecute( sql, [], { transformer: "ids" } )` returns the ids.

### Events

`queryExecute` announces the query [interception points](https://boxlang.ortusbooks.com/boxlang-framework/interceptors/core-interception-points/query-invocations) of BoxLang. Register a listener with `boxRegisterInterceptor( function( data ) { ... }, [ "preQueryExecute" ] )`.

| Event | Data | When |
| --- | --- | --- |
| `onQueryBuild` | `sql`, `bindings`, `options` | Before the statement is prepared. A listener can set `data.sql`. |
| `preQueryExecute` | `sql`, `bindings`, `dbtype` | Just before it runs. |
| `postQueryExecute` | `sql`, `bindings`, `data`, `result`, `executionTime` | After it ran. `data` is the query. |
| `onQueryExecuteError` | `exception`, `executionTime` | When it failed. The error is then thrown: `Application` for the statement, `database` for a parameter that cannot be bound. |

A query served from the query cache announces `preQueryExecute` with `cached` true and `postQueryExecute` with an `executionTime` of 0. A listener of `onQueryExecuteError` that throws does not replace the query's error.

`context`, `pendingQuery` and `executedQuery` are empty structs in the data, because MatchBox has no JVM objects to hand over.

## Transactions and query of queries

Use `transactionBegin`, `transactionCommit` and `transactionRollback` to group database changes.

Query of queries runs SQL over in-memory query data using `dbtype: "query"`; it requires a build with the `qoq` feature. It reads queries by name from the running program and supports `SELECT *` and `alias.*`, joins, `WHERE` with `IN`, `BETWEEN`, `LIKE` and `IS NULL`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `DISTINCT`, `UNION`, `CASE`, subqueries in `FROM` and `IN`, bind parameters, `||` concatenation, the aggregates `count`, `sum`, `avg`, `min`, `max`, `group_concat` and `string_agg`, and the functions `abs`, `ceiling`, `floor`, `sqrt`, `exp`, `power`, `mod`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `lower`, `upper`, `lcase`, `ucase`, `trim`, `ltrim`, `rtrim`, `length`, `left`, `right`, `concat`, `coalesce` and `isnull`. See [source builds](../../getting-started/building-matchbox.md#cargo-features) for custom runtime features and the [query function reference](../functions/queries-and-datasources.md) for available functions.
