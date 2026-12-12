---
title: Structs
description: The order a struct lists its keys in, and which structs keep insertion order.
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
