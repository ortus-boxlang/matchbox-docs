---
title: Transactions
description: transaction blocks, commit, rollback, savepoints, isolation levels and nesting.
icon: phosphor-duotone:arrows-left-right
---

A transaction groups statements so they succeed or fail together. It behaves as it does in BoxLang's [transactions guide](https://boxlang.ortusbooks.com/boxlang-framework/jdbc/transactions).

```boxlang
transaction {
    queryExecute( "UPDATE accounts SET balance = balance - 100 WHERE id = 1", [], { datasource: "main" } );
    queryExecute( "UPDATE accounts SET balance = balance + 100 WHERE id = 2", [], { datasource: "main" } );
}
```

The block commits when it ends, also when it ends with `return`. It rolls back when the body throws, and the error goes on.

## Attributes

| Attribute | Values | Meaning |
| --- | --- | --- |
| `action` | `begin`, `commit`, `rollback`, `setsavepoint`, `releasesavepoint` | For `bx:transaction` with no body, inside a block. Outside a block it is ignored. |
| `isolation` | `read_uncommitted`, `read_committed`, `repeatable_read`, `serializable` | Set when the block opens. Any other value is a `BoxValidationException`. |
| `savepoint` | text | The savepoint to set, roll back to, or release. |
| `datasource` | text | The datasource of the transaction. |

```boxlang
transaction isolation="serializable" datasource="main" {
    // ...
}

transaction {
    bx:transaction action="setsavepoint" savepoint="before";
    queryExecute( "DELETE FROM drafts", [], { datasource: "main" } );
    bx:transaction action="rollback" savepoint="before";
}
```

SQLite takes no isolation level; the setting is ignored there.

## Connections and datasources

A transaction holds one connection, and none is taken until the first query that belongs to it runs. The datasource of that query is the transaction's datasource, unless the block names one. A query on another datasource runs outside the transaction and cannot be rolled back.

A commit or rollback inside the block does not end it: the next statement opens a new database transaction on the same connection. SQLite has one connection per datasource, so a query on the datasource from outside the block runs on that connection and so inside the transaction.

## Functions

| Function | What it does |
| --- | --- |
| `isInTransaction()` | Whether a block is open. |
| `transactionCommit()` | Commits what ran so far. |
| `transactionRollback( [savepoint] )` | Rolls everything back, or back to a savepoint, which stays. |
| `transactionSetSavepoint( name )` | Sets a savepoint. |
| `transactionReleaseSavepoint( name )` | Forgets a savepoint, without committing or rolling back. |

Outside a block the functions fail with an `Application` exception: `Transaction not started; Please place this method call inside a transaction{} block.`

## Savepoints

Names are case-insensitive and cannot be blank. A name cannot be set again while it exists, which is a `database` exception (`Savepoint {} already exists, not creating again`, braces included, as in BoxLang). A name that does not exist is a `database` exception too (`Savepoint not found: name`).

| Operation | Savepoints that remain |
| --- | --- |
| `transactionRollback( name )` | The named savepoint and the earlier ones. |
| `transactionReleaseSavepoint( name )` | Only the earlier ones. |
| `transactionCommit()`, `transactionRollback()`, the end of the block | None. |

A savepoint set before the first query waits, and is created on the connection before that query runs. SQL Server cannot release a savepoint, so releasing one there is a `database` exception.

## Nesting

Nested blocks share the outer transaction, which is BoxLang's default. A rollback inside an inner block rolls back the outer transaction too, and the transaction ends when the outermost block does. `enableNestedTransactions` is not supported.

## Events

A transaction announces `onTransactionBegin`, `onTransactionAcquire`, `onTransactionCommit`, `onTransactionRollback`, `onTransactionSetSavepoint`, `onTransactionReleaseSavepoint`, `onTransactionEnd` and `onTransactionRelease`. See [events](events.md#transaction-events).

## Break and continue

`break` and `continue` inside a block end the block, and the loop around it goes on, as in BoxLang. The block still commits (or rolls back, if it was rolled back).

```boxlang
for ( id in [ 1, 2, 3 ] ) {
    transaction {
        if ( id == 2 ) continue;   // ends this block, then the loop takes id 3
        queryExecute( "INSERT INTO log ( id ) VALUES ( ? )", [ id ], { datasource: "main" } );
    }
}
```

A `break` or `continue` that leaves a `try` runs its `finally` first, anywhere in MatchBox.
