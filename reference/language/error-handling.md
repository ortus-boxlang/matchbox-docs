---
title: Error handling
description: Handle errors with typed catch blocks, finally, throw and rethrow.
icon: phosphor-duotone:warning
---

Use `try` and `catch` to handle errors, and `finally` for cleanup. The [errors lesson](../../course/07-errors-and-control-flow.md) introduces the basics.

## try, catch, finally

```boxlang title="errors-basic.bxs"
try {
    throw( type = "MyError", message = "boom", detail = "more", errorCode = "E1" );
} catch ( any e ) {
    println( e.type & " | " & e.message & " | " & e.detail & " | " & e.errorCode );
} finally {
    println( "finally runs" );
}

try {
    x = 1 / 0;
} catch ( any e ) {
    println( e.type & ": " & e.message );
}

try {
    throw "plain text";
} catch ( any e ) {
    println( e.message );
}

try {
    try {
        throw "inner";
    } catch ( any e ) {
        rethrow;
    }
} catch ( any e ) {
    println( "outer got " & e.message );
}

function f() {
    try {
        return "from try";
    } finally {
        println( "cleanup" );
    }
}
println( f() );
```

Output:

```text
MyError | boom | more | E1
finally runs
Application: You cannot divide by zero.
plain text
outer got inner
cleanup
from try
```

- The caught value is a struct. It holds only what `throw` was given, plus `stackTrace`. `throw( type = "A" )` gives `e.message` as null, and `structKeyExists( e, "type" )` is `false` for `throw( message = "x" )`.
- Errors raised by the VM and the built-in functions have `e.type` set to `Application`, as in BoxLang, for example division by zero, an array index past the end or a missing variable. A failed cast is a `BoxCastException`, so `catch ( BoxCastException e )` and `catch ( Application e )` work as on the JVM.
- The messages follow BoxLang's wording:

| Error | Message |
| --- | --- |
| `1 / 0`, `1 \ 0`, `1 % 0` | `You cannot divide by zero.` |
| `[ 1 ][ 2 ]` | `Array index [2] is out of bounds for an array of length [1]` |
| `[ 1 ][ 0 ]` | `Arrays cannot be accessed by an index of 0.` |
| An undefined variable `nope` | `The requested key [nope] was not located in any scope or it's undefined` |
| `s.nope` where struct `s` has no key `nope` | `The key [nope] was not found in the struct. Valid keys are ([a, b])` |
| `"abc" + 1` | `Can't cast [abc] to a Number.` (`BoxCastException`) |
| `[].first()` | `Cannot return first element of array; array is empty` |
| `[].last()` | `Cannot return last element of array; array is empty` |
| `0 ^ -1` | `Division by zero` |
| `x.a` where `x` is null | `Cannot dereference key [a] on a null object` |
| `listGetAt( "a,b", 5 )` | `Index [5] out of bounds for list with 2 elements.` |
| `javaCast( "int", "abc" )` | `Can't cast [abc] to a int.` (`BoxCastException`) |
| `parseDateTime( "garbage" )` | `Can't cast [garbage] to a DateTime.` |
- `catch ( e )` without the `any` keyword is accepted.
- An uncaught error prints `Error: ...` with the source line and the CLI exits with status 1.

### break and continue

A `break` or `continue` that leaves a `try` or `catch` runs the `finally` block first, innermost first, as in BoxLang.

```boxlang
for ( i = 1; i <= 3; i++ ) {
    try {
        if ( i == 2 ) break;
        println( "try " & i );
    } finally {
        println( "finally " & i );
    }
}
```

```text
try 1
finally 1
finally 2
```

## Typed catches

The first matching catch runs. Types are case-insensitive: `Custom` also matches `Custom.Input`, but not `CustomInput`. Use `any` as a fallback. Errors with no matching catch propagate outward, after `finally` runs.

```boxlang title="catch-selection.bxs"
try {
    throw( type = "Custom.Input", message = "bad value" );
} catch ( Other e ) {
    println( "wrong handler" );
} catch ( "custom" e ) {
    println( e.message );
} catch ( any e ) {
    println( "fallback" );
}
```

```text
bad value
```

You can also inspect `e.type` inside a catch when handling several cases together.

```boxlang title="errors-typed.bxs"
function risky( kind ) {
    throw( type = kind, message = "failed: " & kind );
}

for ( kind in [ "NotFound", "Denied", "Other" ] ) {
    try {
        risky( kind );
    } catch ( any e ) {
        if ( e.type == "NotFound" ) {
            println( "404 " & e.message );
        } else if ( e.type == "Denied" ) {
            println( "403 " & e.message );
        } else {
            println( "unhandled " & e.type );
        }
    }
}
```

Output:

```text
404 failed: NotFound
403 failed: Denied
unhandled Other
```

## Asynchronous errors

An error inside a `runAsync` callback surfaces when you call `get()`. See [async and futures](async-and-futures.md).
