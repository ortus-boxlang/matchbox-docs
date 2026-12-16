---
title: Async and Futures
summary: Futures, executors, threads and locking.
description: Futures, executors, threads and locking.
icon: phosphor-duotone:lightning
order: 14
---

Futures, executors, threads and locking. 40 entries. This page is generated from the MatchBox source; see the [function reference index](index.md) for how to read the tables and what each gate means.

| Function | Forms | Gate | Notes |
| --- | --- | --- | --- |
| `asyncAll` | `asyncAll( ... )` | always |  |
| `asyncAllApply` | `asyncAllApply( ... )` | always | Applies a function to each element in parallel and returns the results in order. |
| `asyncAny` | `asyncAny( ... )` | always |  |
| `asyncRun` | `asyncRun( ... )` | always |  |
| `exceptionGetDetail` | `exceptionGetDetail( ... )` | always |  |
| `exceptionGetMessage` | `exceptionGetMessage( ... )` | always |  |
| `executorDelete` | `executorDelete( ... )` | always |  |
| `executorGet` | `executorGet( ... )` | always |  |
| `executorHas` | `executorHas( ... )` | always |  |
| `executorList` | `executorList( ... )` | always |  |
| `executorNew` | `executorNew( ... )` | always |  |
| `executorShutdown` | `executorShutdown( ... )` | always |  |
| `executorStatus` | `executorStatus( ... )` | always |  |
| `futureCancel` | `futureCancel( ... )`, `future.cancel( ... )` | always |  |
| `futureComplete` | `futureComplete( ... )`, `future.complete( ... )` | always |  |
| `futureCompleteExceptionally` | `futureCompleteExceptionally( ... )`, `future.completeExceptionally( ... )` | always |  |
| `futureCompleteOnTimeout` | `futureCompleteOnTimeout( ... )`, `future.completeOnTimeout( ... )` | always |  |
| `futureExceptionally` | `futureExceptionally( ... )`, `future.exceptionally( ... )` | always | Handles an error in the future with a function. |
| `futureGetAsAttempt` | `futureGetAsAttempt( ... )`, `future.getAsAttempt( ... )` | always |  |
| `futureGetOrDefault` | `futureGetOrDefault( ... )`, `future.getOrDefault( ... )` | always |  |
| `futureIsCancelled` | `futureIsCancelled( ... )`, `future.isCancelled( ... )` | always |  |
| `futureIsCompletedExceptionally` | `futureIsCompletedExceptionally( ... )`, `future.isCompletedExceptionally( ... )` | always |  |
| `futureIsDone` | `futureIsDone( ... )`, `future.isDone( ... )` | always |  |
| `futureJoinOrDefault` | `futureJoinOrDefault( ... )`, `future.joinOrDefault( ... )` | always |  |
| `futureNew` | `futureNew( ... )` | always | Creates a future from a function. |
| `futureOnError` | `futureOnError( ... )`, `future.onError( ... )` | always |  |
| `futureOrTimeout` | `futureOrTimeout( ... )`, `future.orTimeout( ... )` | always |  |
| `futureThen` | `futureThen( ... )`, `future.then( ... )`, `future.thenapply( ... )`, `future.thenasync( ... )` | always | Chains a function onto a future's result. |
| `isInThread` | `isInThread( ... )` | always |  |
| `isThreadAlive` | `isThreadAlive( ... )` | always |  |
| `isThreadInterrupted` | `isThreadInterrupted( ... )` | always |  |
| `lock` | `lock( ... )` | always |  |
| `runThreadInContext` | `runThreadInContext( ... )` | always |  |
| `threadCurrent` | `threadCurrent( ... )` | always |  |
| `threadInterrupt` | `threadInterrupt( ... )` | always |  |
| `threadJoin` | `threadJoin( ... )` | always |  |
| `threadNew` | `threadNew( ... )` | always |  |
| `threadTerminate` | `threadTerminate( ... )` | always |  |
| `yield` | `yield( ... )` | always |  |
| `future.get` | `future.get( ... )` | always | Handled inside the VM; there is no global function with this name. |
