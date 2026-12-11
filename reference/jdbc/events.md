---
title: Events
description: The query and transaction events, the data each carries, and the objects they pass.
icon: phosphor-duotone:broadcast
---

`queryExecute()` and transactions announce BoxLang's [interception points](https://boxlang.ortusbooks.com/boxlang-framework/interceptors/core-interception-points). Register a listener with `boxRegisterInterceptor( function( data ) { ... }, [ "preQueryExecute" ] )`. Without a listener nothing is built or announced.

## Query events

| Event | Data | When |
| --- | --- | --- |
| `onQueryBuild` | `sql`, `bindings`, `options`, `context`, `pendingQuery` | Before the statement is prepared. A listener can set `data.sql`. |
| `preQueryExecute` | `sql`, `bindings`, `cached`, `dbtype`, `context`, `pendingQuery` | Just before it runs. |
| `postQueryExecute` | `sql`, `bindings`, `data`, `result`, `executionTime`, `context`, `pendingQuery`, `executedQuery` | After it ran. `data` is the query. |
| `onQueryExecuteError` | `exception`, `executionTime`, `context`, `pendingQuery` | When it failed. The error is then thrown. |

A query served from the cache announces `preQueryExecute` with `cached` true and `postQueryExecute` with an `executionTime` of 0.

A listener that is a function and throws fails the query with an `Application` exception, `Error invoking IInterceptorLambda`. A listener of `onQueryExecuteError` that throws changes nothing: the query's own error is the one thrown.

### The objects

`pendingQuery` has `getOriginalSql()`, `getSQLWithParamValues()`, `getParameterValues()`, `getCacheKey()`, `getDataSource()` and `getContext()`. `getDataSource()` returns an object with `getOriginalName()`, `getUniqueName()` and `toString()`.

`executedQuery` has `getResults()`, `getResultsAsArray()`, `getResultsAsStruct()`, `getRecordCount()`, `getQueryMeta()` and `getGeneratedKey()`. For a statement that changes rows `getResults()` is empty.

`context` is a plain object with no methods: BoxLang passes its execution context there, which MatchBox has no equivalent of.

## Transaction events

Each carries `context` and `transaction`, and, except `onTransactionBegin`, `connection` (null while the transaction holds none). The savepoint events and `onTransactionRollback` also carry `savepoint`, which is null for a full rollback.

| Event | When |
| --- | --- |
| `onTransactionBegin` | The outermost block opens. |
| `onTransactionAcquire` | The first query takes the connection. |
| `onTransactionSetSavepoint` | `transactionSetSavepoint()` ran. |
| `onTransactionRollback` | A rollback, full or to a savepoint. Also when the body throws. |
| `onTransactionReleaseSavepoint` | `transactionReleaseSavepoint()` ran. |
| `onTransactionCommit` | A commit. The end of a block commits, also after a full rollback inside it, but not when the body threw. |
| `onTransactionEnd` | The outermost block ends. |
| `onTransactionRelease` | The connection goes back to its pool. |

### The transaction objects

`transaction` answers `getDataSource()`, `getIsolationLevel()` (the JDBC constant, or null when the block set none), `getSavepoints()`, `getConnection()` (an `Application` exception when the transaction has no datasource yet), `commit()`, `rollback( [savepoint] )`, `setSavepoint( name )` and `releaseSavepoint( name )`. `onTransactionSetSavepoint` fires before the savepoint exists, so `getSavepoints()` does not list it yet.

`connection` answers `getAutoCommit()` (false), `getTransactionIsolation()`, `getCatalog()` (null), `isReadOnly()`, `isClosed()`, `commit()` and `rollback()`. There is no JDBC connection behind it, so the rest of `java.sql.Connection` is missing.
