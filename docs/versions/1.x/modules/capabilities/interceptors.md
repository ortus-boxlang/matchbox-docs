---
title: Interceptors
description: Listen to MatchBox and module events, and announce events of your own.
icon: phosphor-duotone:broadcast
---

Interceptors are classes that listen for events. A method named after an event runs whenever that event is announced.

## Declare an interceptor

Register interceptors in `configure()`:

```boxlang
// ModuleConfig.bx
function configure() {
    interceptors = [
        { class: "interceptors.Audit", properties: { tag: "audit" } }
    ];
}
```

Relative class names are resolved inside the module, so `interceptors.Audit` is `interceptors/Audit.bx`.

```boxlang
// interceptors/Audit.bx
class {
    function configure() {
        log.info( "Audit ready as #name#" );
    }

    function postModuleLoad( data ) {
        println( "loaded " & data.moduleName );
    }

    function onGreet( data ) {
        println( "[" & properties.tag & "] " & data.message );
    }
}
```

Each interceptor receives `name`, `properties`, `log`, `boxRuntime`, `interceptorService` and `moduleRecord` before its optional `configure()`. The default name is `<class>@<module>`, for example `bxModules.greeter.interceptors.Audit@greeter`.

Interceptors are registered before the module's `onLoad()` and removed after its `onUnload()`.

## Built-in events

| Event | Data |
| --- | --- |
| `preModuleLoad`, `postModuleLoad` | `moduleRecord`, `moduleName` |
| `preModuleUnload`, `postModuleUnload` | `moduleRecord`, `moduleName` |
| `preFunctionInvoke` | `context`, `arguments`, `function`, `name` |
| `postFunctionInvoke` | the same, plus `result` |
| `onFunctionException` | the same, plus the exception |
| `onBIFInvocation` | `context`, `arguments`, `bif`, `name` |
| `postBIFInvocation` | the same, plus `result` and `elapsedNanos` |
| `onBIFException` | the same, plus `exception` and `elapsedNanos` |
| `preTemplateInvoke`, `postTemplateInvoke` | `context`, `template`, `templatePath` |
| `afterBoxClassCreation` | `className`, `context`, `instance`, `noInit` |
| `afterBoxClassInit` | `className`, `context`, `instance`, `result` |
| `onRuntimeStart`, `onRuntimeShutdown`, `onConfigurationLoad` | see [the runtime lifecycle](../lifecycle.md) |
| `onTransaction*`, `preQueryExecute`, `postQueryExecute`, `onQueryBuild` | transaction and query data |

The data is live. This interceptor changes a function's result:

```boxlang
function postFunctionInvoke( data ) {
    if ( data.name == "shout" ) {
        data.result &= "?";
    }
}
```

```boxlang
println( shout( "hi" ) ); // HI!?
```

## Custom interception points

Name the events your module announces in `configure()`:

```boxlang
function configure() {
    customInterceptionPoints = [ "onGreet" ];
}
```

Announce them from the module, or from the application:

```boxlang
boxAnnounce( "onGreet", { message: "Hello, Luis!" } );

// or, inside the module
interceptorService.announce( "onGreet", { message: "Hello, Luis!" } );
```

Announcements run synchronously, in registration order. Handlers share the same data struct, so one handler can change it for the next.

### Stop the chain

A handler that returns `true` stops the remaining handlers for that announcement:

```boxlang
function onGreet( data ) {
    if ( data.message contains "spam" ) return true;
}
```

### Points from annotations

A method marked `@interceptionPoint` registers its own event name, without `customInterceptionPoints`:

```boxlang
class {
    @interceptionPoint
    function onCacheClear( data ) {
        log.info( "cache cleared" );
    }
}
```

Only methods declared in the class itself are discovered, not inherited ones.

## Register at runtime

The interceptor service also works outside `configure()`:

```boxlang
// register an instance you created
audit = new bxModules.greeter.interceptors.Audit();
interceptorService.register( audit );

// create and register by full class name: properties, name, module record
interceptorService.newAndRegister( "bxModules.greeter.interceptors.Audit", { tag: "late" }, "lateAudit", moduleRecord );

// remove one again
interceptorService.unregister( audit );

interceptorService.hasInterceptionPoint( "onGreet" );  // true
interceptorService.getInterceptionPoints();
```

!!! note "One global pool"
    `boxAnnounce( state, data, poolname )` supports only the global pool. Application, request and template event families from the JVM runtime are not announced by MatchBox.

## From a script

Scripts use the same functions as BoxLang. Each returns `true`, except `boxAnnounceAsync`.

| Function | What it does |
| --- | --- |
| `boxRegisterInterceptor( interceptor, states = [] )` | Registers a class instance, or a function or closure for the listed `states`. |
| `boxUnregisterInterceptor( interceptor, states = [] )` | Removes a class instance from the listed states, or from all of them. |
| `boxRegisterInterceptionPoints( states = [], poolname = "global" )` | Makes the names interception points. |
| `boxAnnounce( state, data = {}, poolname = "global" )` | Calls the listeners of `state` and returns `true`. |
| `boxAnnounceAsync( state, data = {}, poolname = "global" )` | Announces on a fiber. Returns a future of the data, or `null` when nothing listens. |
| `boxRegisterRequestInterceptor`, `boxUnregisterRequestInterceptor` | The same as the first two, for the request pool. |

`states` is an array or a comma list. A list is not trimmed, so `"a, b"` is the states `a` and ` b`.

```boxlang
log = [];
boxRegisterInterceptor( ( data ) => log.append( "got " & data.n ), "onTick" );
boxAnnounce( "onTick", { n : 1 } );
println( log.toList() ); // got 1
```

### Pools

There are two pools, `global` and `request`, each with its own listeners and interception points. The runtime announces its events in the global pool. Pass `poolname = "request"` to `boxAnnounce` and `boxRegisterInterceptionPoints`, or use the `...RequestInterceptor` functions, to work in the request pool.

### What to know

- A **class** listens to the methods whose name is an interception point at the moment it is registered, or that carry `@interceptionPoint`. The `states` argument makes those names points first.
- A class method gets `( data, context )`. A function or closure gets `( data )`.
- A function listener that throws surfaces as an `Application` exception, `Error invoking IInterceptorLambda`. A class listener's own exception is kept.
- **A function or closure cannot be unregistered.** BoxLang never finds it again, so `boxUnregisterInterceptor( fn )` returns `true` and the listener keeps running. MatchBox does the same.
- A class registered twice is called twice, and one `boxUnregisterInterceptor` removes one entry.
- A function listener for `preFunctionInvoke`, `postFunctionInvoke` or `onFunctionException` runs for its own invocation on BoxLang and recurses without end. MatchBox does not announce those events for the listener itself.
- Every built-in function is announced as a BIF, also the ones MatchBox implements in BoxLang itself (for example `arrayToList`). What a built-in calls inside is not announced. `throw( ... )` with parentheses is announced as the `throw` BIF (`onBIFInvocation`, then `onBIFException`), like BoxLang. The statement `throw "x"` is not.
