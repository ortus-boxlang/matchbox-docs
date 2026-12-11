---
title: Caching
description: Keep values in memory with cache(), set timeouts, evict old entries and create named caches.
icon: phosphor-duotone:lightning
---

`cache()` gives you a named, in-memory cache that behaves like BoxLang's. Store a value under a key, read it back, and let timeouts and eviction decide how long it stays.

```boxlang
c = cache();                        // the default cache
c.set( "user:1", { name: "Ana" } );

user = c.get( "user:1" );           // an Attempt, not the value
if ( user.isPresent() ) {
    println( user.get().name );     // Ana
}

println( c.get( "missing" ).orElse( "none" ) );   // none
```

## Features at a Glance

- **The BoxLang cache API.** `cache()`, `cacheService()`, `cacheNames()`, `cacheProviders()`, `cacheFilter()` and `systemCacheClear()`, with the methods, errors and events of BoxLang's cache engine.
- **Solid core.** Seven eviction policies (FIFO, LFU, LIFO, LRU, MFU, MRU, Random), eternal and time-lived entries, idle timeouts, a memory threshold, and key filters (wildcard, regular expression and prefix).
- **Pluggable stores.** Memory, black hole, files on disk and a database table (`JDBCStore`).
- **Events.** Listen with `boxRegisterInterceptor()` for every insert, update, removal, registration, replacement and shutdown.
- **Query caching.** `queryExecute( .., { cache: true } )` and `bx:query` keep their results in the cache, under BoxLang's keys.
- **Runs everywhere MatchBox does.** The command line, native binaries, the web server (one cache shared by every worker), AWS Lambda, WebAssembly and ESP32.

## Configuration

Declare caches in the `caches` setting of `boxlang.json`, the same file and the same layout BoxLang reads. MatchBox merges it with the rest of its configuration (`--bx-config` points to another file), and the caches exist before your program runs.

```json
{
  "caches": {
    "default": { "properties": { "maxObjects": 5000 } },
    "prices": { "provider": "BoxCacheProvider", "properties": { "defaultTimeout": 60, "evictionPolicy": "LFU" } }
  }
}
```

A cache named like a built-in one (`default`, `bxSessions`, ...) replaces it: it is built from your properties and the defaults below, and keeps nothing of the built-in's own settings. You can also create caches in code with [`cacheService().createCache()`](#cache-service), and an application can declare its own in `Application.bx` (see [Caches of an application](#caches-of-an-application)). The properties are listed under [Properties](#properties).

## Default Caches

Every MatchBox runtime starts with the caches BoxLang starts with, with the settings of BoxLang's default configuration.

| Cache | Object store | Settings | Hint |
| --- | --- | --- | --- |
| `default` | `ConcurrentStore` | 1000 entries, 3600 s, 1800 s idle | What `cache()` returns, and where cached queries go. |
| `bxSessions` | `ConcurrentStore` | 100000 entries, restarts an entry's life on every read, no idle timeout | BoxLang keeps sessions here. |
| `bxHttpClients` | `ConcurrentStore` | 60 s, 30 s idle | BoxLang keeps its HTTP clients here. |
| `bxCodeSnippets` | `ConcurrentSoftReferenceStore` | 10000 entries | BoxLang keeps source snippets for error contexts here. |
| `bxRegex` | `ConcurrentSoftReferenceStore` | 500 entries | BoxLang keeps compiled regular expressions here. |

MatchBox does not use the last four itself yet (the web server keeps sessions in its own store), so they are empty unless you use them. `cacheNames()` lists them.

## Providers

| Provider | Description |
| --- | --- |
| `BoxCacheProvider` (also `BoxCache`) | The BoxLang cache provider. It can use any of the object stores below. |

`cacheProviders()` lists the registered providers. `registerProvider( name, "BoxCacheProvider" )` adds another name for it, and `removeProvider( name )` removes such a name again. BoxLang takes a JVM class there and loads providers such as Redis from modules, and MatchBox has no JVM, so there are no other providers.

## Object Stores

An object store keeps the entries of a cache. Choose one with the `objectStore` property.

| Store | Description |
| --- | --- |
| `ConcurrentStore` | Entries in memory. The default. |
| `ConcurrentSoftReferenceStore` | Accepted and the same as `ConcurrentStore`: MatchBox has no soft references, so entries never disappear under memory pressure. |
| `BlackHoleStore` | Stores nothing. For switching a cache off. |
| `FileSystemStore` | One file per entry. See [Keeping a cache on disk](#keeping-a-cache-on-disk). |
| `JDBCStore` | One row per entry in a datasource table, shared by processes and machines. See [Keeping a cache in a database](#keeping-a-cache-in-a-database). |

## Eviction Policies

An eviction policy chooses which entries go when a cache holds `maxObjects` entries. Set it with `evictionPolicy`. The name is case sensitive.

| Policy | Evicts first |
| --- | --- |
| `LRU` (Least Recently Used) | The entries not read for the longest time. The default. |
| `MRU` (Most Recently Used) | The most recently read entries. |
| `LFU` (Least Frequently Used) | The entries with the fewest hits. |
| `MFU` (Most Frequently Used) | The entries with the most hits. |
| `FIFO` (First In, First Out) | The oldest entries. |
| `LIFO` (Last In, First Out) | The newest entries. |
| `Random` | Random entries. |

Eternal entries (timeout `0`) are never evicted. A cache reaps itself every `reapFrequency` seconds, and you can call `reap()` yourself. Eviction does not happen when you call `set`. It happens in a reap, which first removes expired entries and then, when the cache holds `maxObjects` entries or more, removes up to `evictCount` entries that are not eternal, chosen by the policy.

```boxlang
small.reap();
println( small.getStats().evictionCount() );
```

## Cache BIFs

| BIF | Purpose | Returns |
| --- | --- | --- |
| `cache()` | Get a cache by name | The cache |
| `cacheFilter()` | Build a filter for key operations | A filter |
| `cacheNames()` | List the registered cache names | An array |
| `cacheProviders()` | List the registered cache providers | An array |
| `cacheService()` | Access the cache service | The service |
| `systemCacheClear()` | Clear system level caches | `null` |

Every read from a cache returns an `Attempt`, an object that may hold your value: see [Keys and values](#keys-and-values).

### cache( cacheName = "default" )

Returns the named cache. Inside an application `cache()` is the application's `default` cache and `cache( "prices" )` finds `<application>:prices` first. It fails with a `BoxValidationException` when the cache does not exist.

```boxlang
c = cache();                          // the default cache
prices = cache( "prices" );
cache().set( "user:1", { name: "Ana" } );
```

### cacheFilter( filter, useRegex = false )

Builds a filter for `get`, `getKeys`, `lookup`, `clearAll` and `getSize`.

```boxlang
c.getKeys( cacheFilter( "user:*" ) );          // wildcard
c.clearAll( cacheFilter( "^order[_-]\d+$", true ) ); // regular expression
```

Wildcards ignore case. `*` matches any run of characters, `?` one character, `[abc]`, `[a-c]` and `[!abc]` are sets, and `\` escapes the next character. A comma does not separate patterns. A regular expression must match the whole key and uses Rust's regex syntax, which has no look-around and no back-references. An invalid pattern fails with `Invalid wildcard:` or `Invalid regex:`.

A closure works as a filter too where BoxLang accepts one.

### cacheNames() and cacheProviders()

```boxlang
println( cacheNames() );        // default, bxSessions, ..., and your own caches
println( cacheProviders() );    // BoxCacheProvider
if ( cacheNames().contains( "prices" ) ) { cache( "prices" ).clearAll(); }
```

### cacheService()

Returns the [cache service](#cache-service).

### systemCacheClear( cacheName = "all" )

Clears system level caches, as BoxLang's function does.

```boxlang
systemCacheClear();             // all of them
systemCacheClear( "query" );    // cached queries
```

| Name | What it clears |
| --- | --- |
| `all` | Everything below |
| `query` | The keys of cached queries (`BL_QUERY_...`) in the default cache |
| `object`, `template` | The default cache |
| `codesnippets`, `http` | The internal cache of that name |
| `applicationdescriptor`, `cfc`, `class`, `classfiles`, `component`, `ct`, `customtag`, `function`, `methodhandle`, `page`, `tag` | Nothing: they name structures of the JVM that MatchBox does not have. BoxLang accepts them and so does MatchBox |

The name ignores case. Any other name fails with a `BoxValidationException`.

## Cache Service

`cacheService()` manages all the caches: it creates, finds, replaces and shuts them down, and keeps the registry of providers.

### Named caches

```boxlang
small = cacheService().createCache( "small", "BoxCacheProvider", {
    maxObjects : 100,
    evictionPolicy : "LRU",
    evictCount : 10,
    defaultTimeout : 600
} );

cache( "small" ).set( "k", "v" );
println( cacheNames() );           // default, small, and BoxLang's internal caches
```

`createCache` fails when the name is taken (`Cache [small] already exists.`); `createCacheIfAbsent` returns the existing cache instead. `getCache( name )` fails with `Cache [x] does not exist. Valid caches are: [..]`, and `createCache` with an unknown provider with `No cache provider with the name [x] is registered. Available providers are: [..]`.

#### Properties


| Property | Default | Meaning |
| --- | --- | --- |
| `maxObjects` | `1000` | Entry count at which a reap starts evicting |
| `evictCount` | `1` | Entries removed per eviction. `0` turns eviction off |
| `evictionPolicy` | `LRU` | `LRU`, `LFU`, `FIFO`, `LIFO`, `MRU`, `MFU` or `Random`. The name is case sensitive |
| `defaultTimeout` | `3600` | Seconds, used when `set` gets no timeout |
| `defaultLastAccessTimeout` | `1800` | Seconds of idleness, used when `set` gets none |
| `useLastAccessTimeouts` | `true` | Whether `reap()` removes idle entries |
| `resetTimeoutOnAccess` | `false` | Whether a read restarts the entry's lifetime |
| `objectStore` | `ConcurrentStore` | `ConcurrentStore`, `ConcurrentSoftReferenceStore`, `BlackHoleStore`, `FileSystemStore` or `JDBCStore` |
| `directory` | none | The folder of a `FileSystemStore`. It is created when missing |
| `datasource` | none | The datasource of a `JDBCStore`. Required |
| `table` | `boxlang_cache` | The table of a `JDBCStore` |
| `autoCreate` | `true` | Whether a `JDBCStore` creates the table when it is missing |
| `reapFrequency` | `120` | Seconds between reaps |
| `freeMemoryPercentageThreshold` | `0` | A reap evicts when the machine's free memory is at or below this percentage. `0` is off |

Values are cast the way BoxLang casts them. `"7"`, `7.0` and `"1e2"` are fine for a number; `7.5` fails with `Can't cast [7.5] to a int.` Booleans accept `true`, `false`, `yes`, `no` and any number. Properties MatchBox does not know stay strings.

### Registering and replacing caches

```boxlang
svc = cacheService();
disk = svc.createCache( "disk", "BoxCacheProvider", { objectStore: "FileSystemStore", directory: "/var/cache/app" } );

svc.shutdownCache( "disk" );            // shut down and unregister
disk.setName( "disk" );
svc.registerCache( disk );              // register a cache you hold, under its own name
svc.replaceCache( "disk", other );      // shut the old one down and register the new one
```

`registerCache( cache )` fails with `Cache [x] already exists.` when the name is taken. `replaceCache( name, cache )` looks the old cache up by `name`, shuts it down with all its events, and registers `cache` under **its own** name, as BoxLang does. `registerProvider( name, "BoxCacheProvider" )` fails with `Custom Provider [x] already exists.` when the name is a provider already.

### Bulk operations

```boxlang
svc.clearAllCaches();       // empty every cache
svc.reapAllCaches();        // expire and evict in every cache
svc.removeAllCaches();      // shut every cache down and unregister it
svc.shutdownCache( "x" );   // one cache; an unknown name does nothing
```

### Caches of an application

An `Application.bx` can declare caches that belong to the application.

```boxlang
class {
    this.name = "shop";
    this.caches = {
        default : { properties : { maxObjects : 500 } },
        prices  : { provider : "BoxCache", properties : { defaultTimeout : 60 } }
    };
}
```

They are created when the application starts, named `shop:default` and `shop:prices`, and shut down when it ends. Inside the application `cache()` is `shop:default`, and `cache( "prices" )` finds `shop:prices`. A name the application did not declare falls back to the global cache of that name, like `bxSessions`. `cacheService().getCache( "default" )` is not application-aware and still returns the global one. A program needs an `Application.bx` with a `this.name` next to it, or the web server, the AWS Lambda runner or the ESP32 runner. On Lambda every invocation is a new VM, so the caches are shared between invocations and hold copies of plain data, as on the server.

## BoxCache Provider

The provider behind `cache()`. A read gives you an `Attempt`; a write takes the key, the value and optional timeouts.

### Keys and values

- Keys are strings and ignore case: `"User:1"` and `"user:1"` are the same entry. `getKeys()` shows the spelling the key was first stored with.
- A value is stored by reference, not copied. If you change a struct after `set`, the cached struct changes too. The one exception is the web server, see [The server shares one cache](#the-server-shares-one-cache).
- `get` returns an `Attempt`. A key that is missing, expired, or holds `null` gives an empty attempt.

An `Attempt` has `isPresent()`, `isEmpty()`, `get()`, `orElse( value )`, `orElseGet( function )`, `ifPresent( function )`, `ifEmpty( function )` and `map( function )`. `get()` on an empty attempt fails with `Attempt is empty`.

### Setting data and timeouts

Timeouts are in seconds.

```boxlang
c.set( "a", 1 );                          // 3600 seconds, 1800 idle
c.set( "b", 2, 60 );                      // 60 seconds
c.set( "c", 3, 3600, 300 );               // gone after 300 idle seconds
c.set( "d", 4, 0 );                       // eternal: never expires, never evicted
c.set( "e", 5, 60, 30, { owner: "ana" } ); // with metadata
c.set( { x: 1, y: 2 } );                  // many values at once
c.set( { x: 1, y: 2 }, 120, 30 );         // many values, with both timeouts
```

An entry expires when it is older than its timeout, or when it has not been read for its last access timeout. `0` for the timeout makes the entry eternal. A negative timeout fails with `Timeout cannot be negative`, and a decimal such as `12.7` fails with `Can't cast [12.7] to a long.`

An expired entry is removed the next time you read it. `getCachedObjectMetadata( key )` returns the entry's `timeout`, `lastAccessTimeout`, `hits`, `created`, `lastAccessed`, `isEternal`, `key`, `cacheName` and `metadata`, or an empty struct when the key is not there.

### Get-or-Set

```boxlang
profile = c.getOrSet( "profile:7", () => loadProfile( 7 ), 120 );
```

The function runs only on a miss, with the same timeout arguments as `set`. If it throws, nothing is stored. A function that returns `null` stores `null`, which reads as a miss, so it runs again next time.

### Lookup and clearing

```boxlang
c.get( "a", "b" );                  // a struct of attempts, one per key
c.lookup( "a" );                    // true or false, and counts as a hit or miss
c.lookupQuiet( "a" );               // does not touch the statistics
c.getQuiet( "a" );                  // does not touch the statistics or the entry
c.clear( "a" );                     // true when the key was there
c.clear( "a", "b" );                // a struct of key: true or false
c.clearAll();                       // empty the cache
c.clearByPrefix( [ "user:" ], 100 ); // up to 100 keys that start with a prefix
```

### Statistics and monitoring

```boxlang
s = c.getStats();
println( s.hits() & " hits, " & s.misses() & " misses, " & s.hitRate() & "%" );
println( s.objectCount() & " entries, " & s.expiredCount() & " expired" );
c.clearStats();
```

`hitRate()` is a whole percentage, rounded down. `objectCount()` counts every entry including expired ones that were not read or reaped yet. Reads made with `getQuiet` and `lookupQuiet` are not counted.

### Provider information

`getName()`, `getType()` (`BoxCacheProvider`), `isEnabled()`, `isReportingEnabled()`, `getConfig()`, `getSize()`, `getKeys()`, `getCacheService()` and `getStoreMetadataReport( limit )` answer what BoxLang's provider answers. `getAsync( key )` returns a future of the attempt, and `reap()` and `shutdown()` run the maintenance and the shutdown by hand.

### Keeping a cache on disk

With `objectStore: "FileSystemStore"` every entry is a file in `directory`, so the cache survives a restart and can be shared by programs that use the same folder.

```boxlang
disk = cacheService().createCache( "disk", "BoxCacheProvider", {
    objectStore : "FileSystemStore",
    directory   : "/var/cache/myapp"
} );
disk.set( "Report", { rows: 12 } );
```

- Files are named after the lower-case key, `report.cache`, with characters a file name cannot hold written as `%XX` (`a/b` is `a%2Fb.cache`). `getKeys()` returns the keys in lower case.
- Only plain data can be stored: strings, numbers, booleans, dates, binary, and arrays and structs of those. `get` returns a fresh copy each time.
- A file that cannot be read counts as a missing entry, and the next `set` replaces it.
- `clearAll()` empties the whole folder, including files that are not cache entries. Use a folder of its own.
- The file format is MatchBox's own. BoxLang on the JVM cannot read these files, and MatchBox cannot read BoxLang's.
- Not available in the browser or on ESP32.

### Keeping a cache in a database

With `objectStore: "JDBCStore"` every entry is a row of a table in a [datasource](query-and-data.md#datasources), so several processes and machines can share one cache and it survives restarts.

```boxlang
datasourceRegister( "main", { driver: "postgresql", host: "db.internal", database: "app", username: "app", password: "secret" } );
shared = cacheService().createCache( "shared", "BoxCacheProvider", {
    objectStore : "JDBCStore",
    datasource  : "main",
    table       : "app_cache"
} );
shared.set( "Report", { rows: 12 } );
```

- Works on SQLite, PostgreSQL, MySQL, MariaDB and SQL Server. The table is created when missing: `objectKey` (the lower-case key, the primary key), `objectValue` (the entry as bytes), and `hits`, `created`, `lastAccessed`, `timeout` and `lastAccessTimeout`.
- Keys are case-insensitive and `getKeys()` returns them in lower case. The entry keeps the spelling of its last `set`.
- Only plain data can be stored, like `FileSystemStore`, and `get` returns a fresh copy each time. The row format is MatchBox's own: BoxLang on the JVM cannot read these tables and MatchBox cannot read BoxLang's.
- Hit counts and access times are written to the row on every `get`, so another process sees them. `table` must be a plain name (letters, digits, `_` and `.`).
- The datasource must be registered before the cache is created, and `this.datasources` of an application is registered first. Not available in the browser or on ESP32.
- BoxLang's own `JDBCStore` does not create its table on SQLite, and reports a hit count of 0 from `getCachedObjectMetadata()` because it reads the entry back from the serialized object, not from the columns. MatchBox does both.

The command line, native programs, WebAssembly, Lambda and ESP32 run one VM and keep the object itself, as BoxLang does.

## Query caching

`queryExecute( sql, params, { cache: true } )` and `bx:query cache="true"` keep the result in a cache, as BoxLang does, so `cache().getKeys()` lists it, `maxObjects` and the eviction policy apply to it, and `systemCacheClear( "query" )` removes it.

```boxlang
q = queryExecute( "SELECT * FROM products WHERE id = :id", { id: 7 },
    { datasource: "shop", cache: true, cacheTimeout: createTimeSpan( 0, 0, 10, 0 ), result: "info" } );
println( info.cached );          // false the first time, true after
```

| Option | Meaning |
| --- | --- |
| `cache` | `true` to read from and write to the cache |
| `cacheKey` | The key. Without one MatchBox builds BoxLang's key (below) |
| `cacheTimeout`, `cacheLastAccessTimeout` | The entry's timeouts. Without them the cache's defaults apply. A negative `cacheTimeout` removes the entry and runs the query without caching |
| `cacheProvider` | The name of the cache. Without it the default cache, an application's `<name>:default` first. An unknown name is an `Application` exception |

- The default key is `BL_QUERY_` followed by the hashes of the statement (with `?` placeholders), of the bound values and of the datasource name, written one after the other, for example `BL_QUERY_144430560233238962745`. When the call gives `username` and `password` their hashes follow. The hash of the values matches BoxLang for strings, whole numbers, booleans and null. A fractional number or binary data can give another key.
- A first run counts two misses and a second run one hit in the cache's statistics, as in BoxLang.
- The result's `cached`, `cacheKey` and `cacheProvider` tell where it came from. `cacheProvider` is set on a cached result only.
- The web server holds a copy of the rows, like any other cached value.
- A cached entry is a query here. BoxLang keeps an internal `ExecutedQuery`, so `cache().get( key )` answers a different object there.
- Give the timeouts as `createTimeSpan()` values, which is what BoxLang accepts.

## The bx:cache component

In templates and scripts, `bx:cache` caches the output of its body, or single values.

```boxlang
bx:cache timespan="0.5" {
    writeOutput( expensiveReport() );    // runs once, then comes from the cache for half a day
}

bx:cache action="put" key="greeting" value="hello" timespan="1";
bx:cache action="get" key="greeting" name="greeting";
bx:cache action="delete" key="greeting";
```

| Attribute | Meaning |
| --- | --- |
| `action` | `cache` (the default, also `optimal` and `content`), `put`, `get`, `delete` or `flush` |
| `key`, `id` | The key. Required for `put` and `get`. Adds to the automatic key of a body |
| `value` | What `put` stores. Without it the output of the body is stored |
| `name` | The variable `get` sets |
| `cacheName` | The cache to use, an application cache first. Without it the default cache |
| `directory` | A folder: uses a file cache of that folder, created when needed |
| `timespan`, `idleTime` | Days. Without `timespan`, `idleTime` is used for both. Without either the entry never expires |
| `throwOnError` | Fail instead of ignoring errors of `put`, `delete` and `flush` |
| `stripWhitespace` | Trim a string result |

Each `bx:cache` tag around a body has an entry of its own, so two tags never share output. `get` on a key that is not there fails with `Attempt is empty`. `clientcache` and `servercache` fail with `The specified cache action [...] is is not valid in the current runtime` (the doubled word is BoxLang's), since nothing in MatchBox handles them. Errors are `Application` exceptions, and an unknown `action` is a `BoxValidationException`.

## Cache Provider Events

A cache announces what happens to it, and you listen with `boxRegisterInterceptor( function, state )`.

```boxlang
boxRegisterInterceptor( ( data ) => println( "stored " & data.key ), "afterCacheElementInsert" );
cache().set( "a", 1 );   // stored a
```

| Event | Data |
| --- | --- |
| `afterCacheElementInsert` | `cache`, `key`, `entry` |
| `afterCacheElementUpdated` | `cache`, `key`, `oldEntry` (an attempt holding the old value), `newEntry` |
| `beforeCacheElementRemoved` | `cache`, `key` |
| `afterCacheElementRemoved` | `cache`, `key`, `cleared` |
| `afterCacheClearAll` | `cache`, and `filter` when a filter was used |
| `afterCacheRegistration` | `cacheService`, `cache` |
| `beforeCacheReplacement` | `cacheService`, `oldCache`, `newCache` |
| `beforeCacheShutdown`, `afterCacheShutdown`, `beforeCacheRemoval` | `cacheService`, `cache` |
| `afterCacheRemoval` | `cacheService`, `cacheName` |

`entry` and `newEntry` have `value()` (an attempt), `key()`, `hits()`, `timeout()`, `isEternal()`, `metadata()` and `toStruct()`. Removals made by an expiring entry or a reap are announced too. `clearQuiet` announces nothing. MatchBox announces a call's events when the call ends, in the order they happened, so a `beforeCacheElementRemoved` listener runs after the entry is already gone.

## Cache Service Events

These belong to the service, not to one cache.

| Event | Data |
| --- | --- |
| `beforeCacheServiceShutdown`, `afterCacheServiceShutdown` | `cacheService` |
| `afterCacheServiceStartup` | Not announced |

- `beforeCacheServiceShutdown` and `afterCacheServiceShutdown` are announced when a program run from the command line, or a native binary, ends. Every cache is shut down in between, with its own events. The web server and the AWS Lambda and ESP32 runners do not announce them yet.
- `afterCacheServiceStartup` is not announced. BoxLang announces it before any script can register a listener, so only a module or the configuration could hear it, and MatchBox has neither.


## The server shares one cache

The web server runs several workers and applications, and each has its own memory, so a cached object cannot be shared by reference. Instead the server keeps one cache for the whole process and stores copies:

- Every worker and application sees the same entries. `clearAll()` clears them for everyone.
- `get` returns a new copy each time. Change the copy, then `set` it again if you want the change kept.
- A change made to a value after `set` is not stored.
- Only plain data can be cached: strings, numbers, booleans, dates, binary, and arrays and structs of those. `set` fails with `A shared cache can only hold plain data, not a function, an object or another value.` for a function, a class instance or a native handle, and for a value that contains itself.

## Keeping a cache in a database

With `objectStore: "JDBCStore"` every entry is a row of a table in a [datasource](../jdbc/datasources.md), so several processes and machines can share one cache and it survives restarts.

```boxlang
datasourceRegister( "main", { driver: "postgresql", host: "db.internal", database: "app", username: "app", password: "secret" } );
shared = cacheService().createCache( "shared", "BoxCacheProvider", {
    objectStore : "JDBCStore",
    datasource  : "main",
    table       : "app_cache"
} );
shared.set( "Report", { rows: 12 } );
```

- Works on SQLite, PostgreSQL, MySQL, MariaDB and SQL Server. The table is created when missing: `objectKey` (the lower-case key, the primary key), `objectValue` (the entry as bytes), and `hits`, `created`, `lastAccessed`, `timeout` and `lastAccessTimeout`.
- Keys are case-insensitive and `getKeys()` returns them in lower case. The entry keeps the spelling of its last `set`.
- Only plain data can be stored, like `FileSystemStore`, and `get` returns a fresh copy each time. The row format is MatchBox's own: BoxLang on the JVM cannot read these tables and MatchBox cannot read BoxLang's.
- Hit counts and access times are written to the row on every `get`, so another process sees them. `table` must be a plain name (letters, digits, `_` and `.`).
- The datasource must be registered before the cache is created, and `this.datasources` of an application is registered first. Not available in the browser or on ESP32.
- BoxLang's own `JDBCStore` does not create its table on SQLite, and reports a hit count of 0 from `getCachedObjectMetadata()` because it reads the entry back from the serialized object, not from the columns. MatchBox does both.

The command line, native programs, WebAssembly, Lambda and ESP32 run one VM and keep the object itself, as BoxLang does.

## What is different from BoxLang

- **The timed reap runs when the cache is used.** The JVM reaps from a timer thread every `reapFrequency` seconds. MatchBox reaps the next time you use the cache after that time, so an expired entry is gone before you can read it. A cache nobody uses keeps its expired entries in memory until it is used again.
- **Stores.** `ConcurrentStore`, `BlackHoleStore`, `FileSystemStore` and `JDBCStore` work. `ConcurrentSoftReferenceStore` is accepted and behaves like `ConcurrentStore`: MatchBox has no soft references, so entries never disappear under memory pressure.
- **Providers.** BoxLang's `registerProvider( name, class )` takes a JVM class. MatchBox has none, so the class is the name of a core provider (`BoxCacheProvider`) and `name` becomes another way to ask for it. `replaceCache( name, cache )` registers the new cache under its own name, as BoxLang does. The command line announces `beforeCacheServiceShutdown` and `afterCacheServiceShutdown` after the last line of a script. `afterCacheServiceStartup` is not announced: BoxLang announces it before any script can listen.
- **Free memory.** `freeMemoryPercentageThreshold` compares against the free memory of the machine, where BoxLang uses the JVM heap. In the browser and on ESP32 there is no reading yet, so it has no effect there.
- **No CFML helpers.** `cacheGet`, `cachePut` and the other CFML cache functions are not provided. Use the object that `cache()` returns.
- **Regular expressions** use Rust's syntax, as described under Filters.
