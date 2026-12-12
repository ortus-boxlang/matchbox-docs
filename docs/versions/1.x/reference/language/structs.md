---
title: Structs
description: Reading and creating keys, the member methods of a struct, the order a struct lists its keys in, and which structs keep insertion order.
icon: phosphor-duotone:brackets-curly
---

A struct lists its keys in BoxLang's order, which is not the order you wrote them in. BoxLang keeps a struct in a Java `ConcurrentHashMap` keyed by the lower case name, and MatchBox reproduces the order that map gives, including how it changes as the struct grows.

```boxlang
println( { b: 2, a: 1, c: 3 }.keyList() );
println( { name: 1, age: 2, boss: 3, id: 4 }.keyList() );
```

```text
a,b,c
boss,id,name,age
```

The order is the same everywhere keys are listed: `structKeyArray()`, `structKeyList()`, `for` loops, `each`, `map`, `filter`, `reduce` and `jsonSerialize()`.

## Keeping insertion order

Use an ordered struct when the order matters:

```boxlang
s = structNew( "ordered" );
s.z = 1;
s.a = 2;
println( s.keyList() );
```

```text
z,a
```

`structNew( "linked" )` is the same. These also keep insertion order, as they do in BoxLang:

- the struct `jsonDeserialize()` returns,
- the row of a query (`query.getRow( 1 )`, a `for` loop over a query),
- the struct `structToSorted()` returns, which is sorted by key.

`structSort()` keeps the order the struct lists its keys in for values that tie.

## Reading a key

Reading a key a struct does not have is an error, as in BoxLang. The message names the key and lists the keys the struct does have, in the order it lists them. After twenty keys it ends with `... +N more`.

```boxlang
s = { a: 1, b: 2 };
try {
    println( s.nope );
} catch ( any e ) {
    println( e.type & ": " & e.message );
}
```

```text
Application: The key [nope] was not found in the struct. Valid keys are ([a, b])
```

`s[ "nope" ]` fails the same way. These forms do not fail:

```boxlang
println( s.nope ?: "default" );
println( isNull( s.nope ) );
println( s.get( "nope" ) ?: "null" );
println( s.getOrDefault( "nope", "fallback" ) );
println( structFind( s, "nope", "fallback" ) );
```

```text
default
true
null
fallback
fallback
```

`structFind( s, "nope" )` without a default fails with `The key [nope] could not be found in the struct`. A `?.` only guards the step it is on: `s?.nope` is null, but `s?.nope.child` fails because `.child` reads from null.

The [`cgi` scope](scopes.md#web-scopes) is the one struct that answers an empty string for a key it does not have.

### Creating nested structs

Assigning to a key of a key that does not exist yet creates the structs on the way:

```boxlang
config = {};
config.db.host = "localhost";
println( config.db.host );
```

```text
localhost
```

## Member methods

A struct has the methods of BoxLang's `Struct` class next to the member functions of the built-in functions (`s.keyExists( "a" )`, `s.map( fn )` and so on). They return what they return in BoxLang:

| Member | Result |
| --- | --- |
| `get( key )`, `getRaw( key )` | The value, or null when the key is missing |
| `getOrDefault( key, default )` | The value, or the default |
| `put( key, value )` | The value the key had before, or null |
| `putIfAbsent( key, value )` | The value the key already has, or null when it was added |
| `tryPutIfAbsent( key, value )` | `true` when the key was added |
| `putAll( struct )`, `addAll( struct )` | Nothing (null) |
| `remove( key )` | The removed value |
| `containsKey( key )`, `containsValue( value )` | Boolean |
| `size()` | The number of keys |
| `values()` | An array of the values |
| `getKeys()`, `getKeysAsStrings()` | An array of the keys |
| `getType()`, `getBoxTypeName()`, `isSoftReferenced()` | The kind of struct, the name `Struct` and a boolean |
| `getAsString( key )`, `getAsNumber( key )`, `getAsBoolean( key )`, `getAsArray( key )`, `getAsStruct( key )`, `getAsQuery( key )`, `getAsDateTime( key )` | The value when it already has that type. Any other value raises a cast error |

```boxlang
s = { a: 1 };
println( s.put( "a", 2 ) & " " & s.a );
println( s.putIfAbsent( "a", 3 ) & " " & s.a );
println( s.putIfAbsent( "b", 3 ) ?: "null" );
println( s.remove( "a" ) & " " & s.size() );
println( s.containsKey( "b" ) & " " & s.containsValue( 3 ) );
```

```text
1 2
2 2
null
2 1
true true
```

These JVM-only members of the class are not provided: the stream and iterator methods, `entrySet()`, `getAsInteger()`, `getAsLong()`, `getAsDouble()` and the other Java number types, `getAsBoxFile()`, `getAsXML()` and `getFromPath()`. A `getAs*` call that finds the wrong type raises MatchBox's cast error instead of a Java `ClassCastException`.
