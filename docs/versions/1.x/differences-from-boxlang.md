---
title: BoxLang Compatibility
description: How MatchBox relates to BoxLang on the JVM, and what changes across deployment targets.
icon: phosphor-duotone:arrows-left-right
---

MatchBox is an independent Rust runtime for BoxLang. It shares the language's core syntax and programming model while bringing it to native binaries, browsers, WASI hosts and ESP32 devices.

## Familiar language, different runtime

You can use variables, strings, arrays, structs, functions, closures, classes, loops and error handling. MatchBox also provides built-in functions for common work such as JSON, dates, collections and file handling.

Start with the [course](course/index.md) or browse the [language reference](reference/language/index.md).

## Choose the target for your application

| Target | Best suited to |
| --- | --- |
| [Native](building-and-deploying/native-builds.md) | CLI tools, local applications and services with access to the host system. |
| [Browser](building-and-deploying/javascript-and-wasm.md) | Client-side applications and libraries, using WebAssembly and JavaScript integration. |
| [WASI](building-and-deploying/wasm-container.md) | Experimental WebAssembly workloads outside the browser. |
| [ESP32](building-and-deploying/esp32.md) | Embedded applications with device-specific APIs and resource limits. |

Native Fusion lets you add Rust code on all targets. The Rust code and its dependencies must support the chosen target.

## Home, configuration and `.env` files

MatchBox follows the BoxLang CLI, with its own names so the two runtimes never read each other's files. It does not read `~/.boxlang`, `BOXLANG_HOME` for runtime settings or `~/.box.env`. The config file format is the same `boxlang.json`, layered from the home, the project and `--bx-config`.

| | BoxLang | MatchBox |
| --- | --- | --- |
| Home | `~/.boxlang` | `~/.matchbox` |
| Runtime config | `config/boxlang.json` in the home | `config/boxlang.json` in the MatchBox home |
| User env file | `~/.box.env` | `~/.matchbox.env` |
| Project env file | `.env` | `.env` |

Only part of the BoxLang config format is used so far: `debugMode` and `logging`, with `writeLog()` and `bx:log` writing to those loggers. See [Configuration](reference/configuration.md#runtime-home).

## Host APIs and modules

The JVM runtime has direct access to Java libraries and the broader JVM ecosystem. MatchBox uses its own host integrations and native modules. A JVM library or module may need a MatchBox backend rather than running unchanged.

- [Modules](modules/index.md) add shared BoxLang code and optional native functionality.
- [Java interop](reference/language/java-interop.md) is experimental and is not available in the browser.
- [Web development](building-and-deploying/web-server.md) provides templates, routes and request scopes on server builds.
- [Database access](reference/jdbc/index.md) depends on the build and driver. There is no JDBC, so `bx:storedProc` and the JDBC objects behind event data are missing, `enableNestedTransactions` is not supported.
- [Numbers](reference/language/numbers-and-durations.md) are 64 bit floating point: a number beyond 2^53 is rounded, and a division prints 16 digits where BoxLang prints 34.
- [Caching](reference/language/caching.md) follows BoxLang's cache API. The timed reap runs when the cache is used, not from a timer thread, a file store and a database store (`JDBCStore`) whose files and tables only MatchBox can read, and no soft-reference store (`ConcurrentSoftReferenceStore` behaves like `ConcurrentStore`). On the web server one cache is shared by every worker and it holds copies, so an object you change after `set` or `get` is not changed in the cache.

The browser playground runs locally without files, networking, Java or JIT. It is useful for learning the language, not for testing every host integration.

## Language differences

Code written for BoxLang on the JVM runs the same, with these exceptions:

- **Members of the collection classes.** A struct, an array and a query have the methods of BoxLang's classes, with the same return values (see [structs](reference/language/structs.md#member-methods), [arrays](reference/language/arrays.md) and [queries](reference/language/query-and-data.md#members-of-the-query-class)). The methods that return Java objects are missing: streams, iterators, `entrySet()`, `getAsInteger()` and the other Java number types, `getAsBoxFile()`, `getAsXML()`, `getFromPath()`, and `hash()` and `bxDump()` as members. A failed `getAs*` raises a cast error and not a `ClassCastException`.
- **Undefined function.** Calling a function that does not exist raises `The requested key [name] was not located in any scope or it's undefined`, where BoxLang says `Function [name] not found`. Both are an `Application` error.
- **Closures in inner functions.** A closure created inside a function declared inside another function can read the locals of the outer one. BoxLang throws.
- **The `local` scope at the top of a script.** It does not exist, so `local.a.b = 1` outside a function fails. Inside a function it works.
- **Messages with Java class names.** An error that BoxLang words with a Java class, such as a `ClassCastException`, has MatchBox's own wording.

## Moving an application

Start with the application logic, then check its libraries and host APIs. Run a small example on the target you intend to ship, especially when moving an existing JVM application.

For changes and open bugs, use the [changelog](https://github.com/ortus-boxlang/matchbox/blob/develop/CHANGELOG.md) and [issue tracker](https://github.com/ortus-boxlang/matchbox/issues).
