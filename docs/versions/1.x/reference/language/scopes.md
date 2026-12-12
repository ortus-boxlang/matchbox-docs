---
title: Scopes
description: Variables, function arguments, closures and web request scopes in MatchBox.
icon: phosphor-duotone:stack
---

A scope is a named place to store variables. Scripts, functions, classes and web requests each provide context for the values you use.

## Scripts and functions

At script level, bare names and `variables` refer to script variables. Inside functions, use `var` or `local` for local values and `arguments` for parameters.

```boxlang title="scope-function.bxs"
function greet( name, greeting = "Hello" ) {
    var message = greeting & ", " & arguments.name;
    return message;
}

println( greet( "Ann" ) );
println( greet( greeting = "Hi", name = "Bob" ) );
```

```text
Hello, Ann
Hi, Bob
```

A script declares its functions before it runs, so a call can come before the `function` statement. The same holds for the functions at the top level of an included file. A function declared inside another function is declared when that function starts, and it can use the function's locals: see [functions inside functions](functions.md#functions-inside-functions).

```boxlang
println( greet( "Ann" ) );

function greet( name ) {
    return "Hello, " & name;
}
```

```text
Hello, Ann
```

## Undefined variables

At the top of a script and inside a function alike, reading a name that no scope has is an error:

```boxlang
try {
    println( missing );
} catch ( any e ) {
    println( e.message );
}
```

```text
The requested key [missing] was not located in any scope or it's undefined
```

The first name of a `?:`, `isNull()` or `?.` chain may be undefined, and gives null: `missing ?: "default"` is `default` and `isNull( missing.deep )` is `true`. Assigning through a scope creates the structs on the way, so `variables.cache.hits = 1` creates `cache`.

## Closures

A closure can use values from its enclosing function:

```boxlang title="scope-closures.bxs"
function adder( amount ) {
    return value => value + amount;
}

addFive = adder( 5 );
println( addFive( 10 ) );
```

```text
15
```

## Classes

Inside a class, `this` holds public state and `variables` holds private instance state. See [classes](classes.md).

## Web scopes

When serving templates, MatchBox provides scopes for the current request:

| Scope | Contents |
| --- | --- |
| `url` | Query-string parameters. |
| `form` | Posted form fields. |
| `cookie` | Request cookies. |
| `session` | State associated with the session cookie. |
| `cgi` | Request information such as the method and path. A variable the request does not have reads as an empty string. |

Web scopes belong to the server environment, not an ordinary CLI script. Session storage and application lifecycle depend on the server you use; see [Web server](../../building-and-deploying/web-server.md).
