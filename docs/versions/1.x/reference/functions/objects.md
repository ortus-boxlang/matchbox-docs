---
title: Native Object Methods
summary: Methods of the objects that built-in functions and the runtimes return.
description: Methods of the objects that built-in functions and the runtimes return.
icon: phosphor-duotone:cube
order: 21
---

Some built-in functions return native objects (a query, a file handle, a watcher, ...). These objects have their own methods, listed here by object. Method names are matched without regard to case. Web server, Lambda and TUI objects are only available in those runtimes or builds; the gate is shown for each object.

## $bx

Gate: always. 7 methods.

`$class`, `getClass`, `getMeta`, `getTarget`, `meta`, `registerChangeListener`, `removeChangeListener`

## $bx.$class

Gate: always. 3 methods.

`getName`, `getSimpleName`, `toString`

## AstNode

Gate: always. 9 methods.

`edge`, `kinds`, `lex`, `name`, `position`, `returnType`, `text`, `toStruct`, `typeName`

## Attempt

Gate: always. 18 methods.

`get`, `getOrDefault`, `getOrFail`, `getOrSupply`, `hasFailed`, `ifEmpty`, `ifFailed`, `ifPresent`, `ifSuccessful`, `isEmpty`, `isNull`, `isPresent`, `map`, `orElse`, `orElseGet`, `orThrow`, `toString`, `wasSuccessful`

## Cache

Gate: always. 27 methods.

`clear`, `clearAll`, `clearByPrefix`, `clearQuiet`, `clearStats`, `get`, `getAsync`, `getCachedObjectMetadata`, `getCacheService`, `getConfig`, `getkeys`, `getName`, `getOrSet`, `getQuiet`, `getSize`, `getStats`, `getStoreMetadataKeyMap`, `getStoreMetadataReport`, `getType`, `isEnabled`, `isReportingEnabled`, `lookup`, `lookupQuiet`, `reap`, `set`, `setName`, `shutdown`

## CacheEntry

Gate: always. 13 methods.

`cacheName`, `created`, `getMemento`, `hits`, `isEternal`, `key`, `lastAccessed`, `lastAccessTimeout`, `metadata`, `rawValue`, `timeout`, `toStruct`, `value`

## CacheFilter

Gate: always. 1 method.

`test`

## CacheService

Gate: always. 18 methods.

`clearAllCaches`, `createCache`, `createCacheIfAbsent`, `createDefaultCache`, `getCache`, `getDefaultCache`, `getProvider`, `getRegisteredCaches`, `getRegisteredProviders`, `hasCache`, `hasProvider`, `reapAllCaches`, `registerCache`, `registerProvider`, `removeAllCaches`, `removeProvider`, `replaceCache`, `shutdownCache`

## CacheStats

Gate: always. 12 methods.

`evictionCount`, `expiredCount`, `garbageCollections`, `hitrate`, `hits`, `lastReapDateTime`, `misses`, `objectCount`, `reapCount`, `size`, `started`, `toStruct`

## Duration

Gate: always. 18 methods.

`abs`, `compareTo`, `equals`, `getNano`, `getSeconds`, `isNegative`, `isZero`, `minus`, `multipliedBy`, `negated`, `plus`, `toDays`, `toHours`, `toMillis`, `toMinutes`, `toNanos`, `toSeconds`, `toString`

## ExecutedQuery

Gate: `bif-datasource`. 6 methods.

`getGeneratedKey`, `getQueryMeta`, `getRecordCount`, `getResults`, `getResultsAsArray`, `getResultsAsStruct`

## Executor

Gate: always. 2 methods.

`name`, `submit`

## File

Gate: `bif-io`. 11 methods.

Created by fileOpen.

`append`, `close`, `isEof`, `read`, `readAll`, `readLine`, `seek`, `skipBytes`, `toString`, `write`, `writeLine`

## Key

Gate: always. 3 methods.

`getName`, `getNameNoCase`, `toString`

## LambdaContext

Gate: `matchbox-lambda-runner`. 11 methods.

`getAwsRequestId`, `getClientContext`, `getFunctionName`, `getFunctionVersion`, `getIdentity`, `getInvokedFunctionArn`, `getLogger`, `getLogGroupName`, `getLogStreamName`, `getMemoryLimitInMb`, `getRemainingTimeInMillis`

## LambdaLogger

Gate: `matchbox-lambda-runner`. 1 method.

`log`

## Middleware

Gate: `server`. 1 method.

`buildStaticFiles`

## NextMiddleware

Gate: `server`. 1 method.

`run`

## PendingQuery

Gate: `bif-datasource`. 7 methods.

`getCacheKey`, `getContext`, `getDatasource`, `getOriginalSql`, `getParameterValues`, `getSql`, `getSQLWithParamValues`

## Query

Gate: `bif-datasource`. 65 methods.

Created by queryNew. The properties recordCount and columnCount are available.

`add`, `addColumn`, `addData`, `addEmptyRow`, `addRow`, `addRows`, `append`, `cell`, `clear`, `clonecolumns`, `columnArray`, `columnCount`, `columnData`, `columnExists`, `columnList`, `columnRef`, `contains`, `containsAll`, `currentRow`, `deleteColumn`, `deleteRow`, `duplicate`, `findColumn`, `getBoxTypeName`, `getCell`, `getColumn`, `getColumnArray`, `getColumnData`, `getColumnDataAsArray`, `getColumnIndex`, `getColumnList`, `getColumnMeta`, `getColumnNames`, `getColumns`, `getResult`, `getRow`, `getRowAsStruct`, `getRowAsStructRaw`, `hasColumn`, `hasColumns`, `insertAt`, `insertQueryAt`, `isEmpty`, `keyExists`, `len`, `length`, `prepend`, `recordCount`, `reorder`, `reverse`, `rowData`, `rowSwap`, `setCell`, `setColumnNames`, `setCurrentRow`, `setRow`, `size`, `slice`, `sortColumn`, `swapRow`, `toArray`, `toArrayOfStructs`, `toModifiable`, `toSet`, `toUnmodifiable`

## QueryDataSource

Gate: `bif-datasource`. 3 methods.

`getOriginalName`, `getUniqueName`, `toString`

## RequestContext

Gate: `server`. 44 methods.

`clearSession`, `getCollection`, `getCookie`, `getCurrentRoute`, `getExcept`, `getHttpContent`, `getHttpCookie`, `getHttpHeader`, `getHttpHeaderCount`, `getHttpHeaders`, `getHttpMethod`, `getOnly`, `getPath`, `getPrivateCollection`, `getPrivateValue`, `getQueryParams`, `getRemoteAddr`, `getRequestMethod`, `getRouteParams`, `getSession`, `getSessionValue`, `getUrl`, `getValue`, `invalidateSession`, `isAjax`, `isJson`, `paramPrivateValue`, `paramSessionValue`, `paramValue`, `privateValueExists`, `renderData`, `renderHtml`, `renderJson`, `renderTemplate`, `renderText`, `sessionExists`, `setCookie`, `setHttpCookie`, `setHttpHeader`, `setHttpStatus`, `setSessionValue`, `setValue`, `setView`, `valueExists`

## RouteGroup

Gate: `server`. 9 methods.

`buildWebhook`, `delete`, `get`, `group`, `patch`, `post`, `put`, `use`, `webhook`

## ScheduledTask

Gate: always. 55 methods.

`between`, `cron`, `delay`, `disable`, `enable`, `endOn`, `endOnTime`, `every`, `everyDay`, `everyDayAt`, `everyHour`, `everyHourAt`, `everyMinute`, `everyMonth`, `everyMonthOn`, `everySecond`, `everyWeek`, `everyWeekOn`, `everyYear`, `everyYearOn`, `inDays`, `inHours`, `inMicroseconds`, `inMilliseconds`, `inMinutes`, `inNanoseconds`, `inSeconds`, `onFirstBusinessDayOfTheMonth`, `onFridays`, `onLastBusinessDayOfTheMonth`, `onMondays`, `onOneServer`, `onSaturdays`, `onSundays`, `onThursdays`, `onTuesdays`, `onWednesdays`, `onWeekdays`, `onWeekends`, `setCluster`, `setDayOfTheMonth`, `setDayOfTheWeek`, `setDisabled`, `setFirstBusinessDay`, `setGroup`, `setLastBusinessDay`, `setMethod`, `setNoOverlaps`, `setTimezone`, `setWeekdays`, `setWeekends`, `spacedDelay`, `startOn`, `startOnTime`, `withNoOverlaps`

## Scheduler

Gate: always. 22 methods.

`clearTasks`, `configure`, `getRegisteredTasks`, `getSchedulerName`, `getTaskRecord`, `getTaskStats`, `getTimezone`, `hasStarted`, `hasTask`, `isRunning`, `isShuttingDown`, `onShutdown`, `onStartup`, `removeTask`, `restart`, `setSchedulerName`, `setTimezone`, `shutdown`, `startup`, `startupTask`, `task`, `xtask`

## ServerApp

Gate: `server`. 12 methods.

`buildWebhook`, `delete`, `enableWebsockets`, `every`, `get`, `group`, `listen`, `patch`, `post`, `put`, `use`, `webhook`

## Soap

Gate: always. 2 methods.

Created by soap. getOperations always returns add, subtract, multiply and divide.

`getOperations`, `getStatistics`

## StringBuilder

Gate: always. 18 methods.

Created by stringBuilderNew. The append method returns the builder, so calls can be chained.

`append`, `clear`, `contains`, `containsNoCase`, `delete`, `endsWith`, `find`, `findNoCase`, `insert`, `left`, `mid`, `prepend`, `replace`, `reverse`, `right`, `startsWith`, `toString`, `trim`

## Thread

Gate: always. 12 methods.

`getId`, `getName`, `getpriority`, `getState`, `interrupt`, `interrupted`, `isAlive`, `isdaemon`, `isInterrupted`, `isvirtual`, `join`, `threadId`

## TimeUnit

Gate: always. 2 methods.

`name`, `toString`

## Transaction

Gate: `bif-datasource`. 9 methods.

`commit`, `getBoxConnection`, `getConnection`, `getDatasource`, `getIsolationLevel`, `getSavepoints`, `releaseSavepoint`, `rollback`, `setSavepoint`

## TransactionConnection

Gate: `bif-datasource`. 7 methods.

`commit`, `getAutoCommit`, `getCatalog`, `getTransactionIsolation`, `isClosed`, `isReadOnly`, `rollback`

## tui.App

Gate: `bif-tui`. 3 methods.

`is_quit`, `run`, `stop`

## tui.Block

Gate: `bif-tui`. 5 methods.

`border`, `build`, `setWidget`, `title`, `zindex`

## tui.Button

Gate: `bif-tui`. 4 methods.

`build`, `label`, `onClick`, `zindex`

## tui.HBox

Gate: `bif-tui`. 3 methods.

`add`, `build`, `zindex`

## tui.Input

Gate: `bif-tui`. 5 methods.

`build`, `placeholder`, `prompt`, `value`, `zindex`

## tui.List

Gate: `bif-tui`. 6 methods.

`addItem`, `build`, `clear`, `selected`, `style`, `zindex`

## tui.ProgressBar

Gate: `bif-tui`. 4 methods.

`build`, `completed`, `total`, `zindex`

## tui.Table

Gate: `bif-tui`. 1 method.

`build`

## tui.Text

Gate: `bif-tui`. 6 methods.

`align`, `bold`, `build`, `color`, `text`, `zindex`

## tui.TUI

Gate: `bif-tui`. 24 methods.

`begin_frame`, `border`, `capabilities`, `clear`, `clear_widgets`, `end_frame`, `fill`, `gradient`, `image_support`, `init`, `is_dirty`, `poll_event`, `print`, `raw`, `raw_pending`, `render_to_string`, `render_widget`, `render_widget_z`, `set_dirty`, `set_mouse`, `set_mouse_motion`, `shutdown`, `size`, `text`

## tui.VBox

Gate: `bif-tui`. 3 methods.

`add`, `build`, `zindex`

## Watcher

Gate: always. 9 methods.

`getName`, `getStateAsString`, `isRunning`, `isStopped`, `poll`, `restart`, `shutdown`, `start`, `stop`

## WatcherEvent

Gate: always. 4 methods.

`getKind`, `getPath`, `getRelativePath`, `getWatchRoot`

## WatcherName

Gate: always. 1 method.

`getName`

## web

Gate: `server`. 2 methods.

`secureEquals`, `server`

## WebhookBuilder

Gate: `server`. 8 methods.

`path`, `prefix`, `replayHeader`, `replayTtlSeconds`, `secret`, `signatureHeader`, `timestampHeader`, `toleranceSeconds`

## WebSocketChannel

Gate: `server`. 13 methods.

`broadcastBytes`, `broadcastJson`, `broadcastMessage`, `broadcastText`, `close`, `getHttpHeader`, `getId`, `getPath`, `getUrl`, `sendBytes`, `sendJson`, `sendMessage`, `sendText`

## Worker

Gate: `server`. 2 methods. Not built for wasm32 targets.

`status`, `submit`

## Zone

Gate: always. 2 methods.

`getId`, `toString`
