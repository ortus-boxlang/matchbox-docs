---
title: Querying
description: queryExecute, its options and return types, result details, caching, transformers and errors.
icon: phosphor-duotone:magnifying-glass
---

`queryExecute( sql [, params [, options ]] )` runs a statement and returns a query.

```boxlang
employees = queryExecute(
    "SELECT * FROM employees WHERE department = ? AND age > ?",
    [ "Sales", 30 ],
    { datasource: "main" }
);
```

## Parameters

Pass an array for positional `?` placeholders, or a struct for named `:name` placeholders. An element can be a struct with `value`, `sqltype` (for example `CF_SQL_INTEGER` or `varchar`) and `null`. A value that cannot be bound is a `database` exception.

## Options

| Option | Meaning |
| --- | --- |
| `datasource` | Datasource name. The default is `default`. |
| `dbtype` | `"query"` runs a [query of queries](query-of-queries.md). |
| `returnType` | `query` (default), `array` (an array of row structs) or `struct` (a struct keyed by `columnKey`, each key holding an array of rows). |
| `columnKey` | Column that keys a `struct` result. Required for it. |
| `maxRows` | Most rows to return. Zero or less means all. |
| `result` | Name of a variable that receives the [result details](#result-details). |
| `timeout` | Seconds a statement may run. Zero or less means no limit. See [timeouts](#timeouts). |
| `username`, `password` | Connect this call as another user. See [datasources](datasources.md#connecting-as-another-user). |
| `transformer` | A function, or a class with `transform( query, metadata )`, that turns the query into the return value. It replaces `returnType`. |
| `cache`, `cacheKey`, `cacheTimeout`, `cacheProvider`, `cacheLastAccessTimeout` | Cache the result. |

`fetchSize` is accepted and has no effect, because there is no JDBC statement to tune.

An `Application.bx` can set defaults for the options of every call in `this.queryOptions`, and name transformers in `this.queryTransformers`. A call's own options win.

```boxlang
class {
    this.name = "myapp";
    this.queryOptions = { returnType: "array" };
    this.queryTransformers = { ids : ( query, meta ) => queryColumnData( query, "id" ) };
}
```

Then `queryExecute( sql, [], { transformer: "ids" } )` returns the ids. A transformer name is looked up in `this.queryTransformers`; a class name given as text is not instantiated, in BoxLang 1.21 either.

## The `bx:query` component

In a template, `bx:query` runs the same code. Its body is the SQL, `#expression#` in the body is an expression, and each `bx:queryParam` binds a value. The attributes are the options above, and `name` is the variable that receives the result.

```text
<bx:query name="people" datasource="main" maxRows="10">
    SELECT id, name FROM people
    WHERE id IN ( <bx:queryParam value="#ids#" sqltype="integer" list="true"> )
      AND name = <bx:queryParam value="#name#" sqltype="varchar">
</bx:query>
```

| `bx:queryParam` attribute | Meaning |
| --- | --- |
| `value` | The value to bind. |
| `sqltype` | The SQL type, with or without the `CF_SQL_` prefix: `integer`, `bigint`, `double`, `decimal`, `bit`, `boolean`, `varchar`, `date` and the rest. |
| `null` | Bind NULL whatever the value is. |
| `list`, `separator` | The value is a list (default separator `,`), and each item gets a placeholder. |
| `maxLength`, `scale` | Accepted. |

`bx:queryParam` has no closing tag. The same parameter structs work in `queryExecute( sql, [ { value: 2, sqltype: "integer", null: false, list: false } ] )`.

## Result details

The struct named by `result` holds the same keys as BoxLang's:

| Key | Value |
| --- | --- |
| `sql` | The statement with the values filled in: between quotes as they are, a value of a numeric `sqltype` as a number, `bit` as 1 or 0, `boolean` as `true` or `false`, and a null as `'null'`. |
| `sqlParameters` | The bound values. |
| `recordCount` | Rows returned, or changed. |
| `columnList` | The column names. |
| `columnMetadata` | A struct per column: `name`, `index`, `type`, `sqltype`, `nullable`, `readOnly`, `maxLength`. |
| `executionTime` | Milliseconds. |
| `cached`, `cacheKey`, `cacheProvider`, `cacheTimeout`, `cacheLastAccessTimeout` | The cache state. `cacheKey` is the key you gave, or `BL_QUERY_<hash>-<hash>`. |
| `hashcode`, `type` | A hash of the statement, and `Query`. |
| `updateCount`, `generatedKey` | For `INSERT`, `UPDATE` and `DELETE`: rows changed, and the key the database generated (SQLite: the `rowid`). |

`cacheTimeout` and `cacheLastAccessTimeout` are numbers of seconds. BoxLang returns `java.time.Duration` objects for them.

## Timeouts

`timeout` is read as BoxLang's JDBC drivers read it.

| Driver | What happens |
| --- | --- |
| SQLite | Sets the busy timeout, the time to wait for a lock. A running statement is never stopped, as in BoxLang. |
| MySQL, MariaDB | A watchdog runs `KILL QUERY` when the time is up, and the call fails with a `database` exception. |
| PostgreSQL | A watchdog sends a cancel request, and the call fails with a `database` exception. |
| SQL Server | The statement cannot be cancelled from outside, so the call fails with a `database` exception once the statement ends. |

Inside a [transaction](transactions.md) the same rules apply on the transaction's connection.

## Caching

`cache: true` keeps the result under `cacheKey`, or under a key built from the datasource, the user, the statement and the parameters. A write does not clear the cache, as in BoxLang: use `cacheTimeout` or a `cacheKey` you control.

## Errors

A failed statement is a `database` exception (an `Application` exception for a query of queries). An unknown datasource is a `database` exception too. A listener of `onQueryExecuteError` sees the error before it is thrown. See [events](events.md).
