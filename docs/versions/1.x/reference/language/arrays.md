---
title: Arrays
description: What the array functions and the members of BoxLang's Array class return, which index each one counts from, and what an empty array does.
icon: phosphor-duotone:brackets-square
---

An array in BoxLang counts from 1. The functions and the member functions built on them (`arrayAppend`, `a.deleteAt( 2 )`) follow that. The class behind an array is a Java list, though, and its own methods count from 0. MatchBox has both sets, with the index base and the return value each has in BoxLang.

## What the functions return

`arrayAppend`, `arrayPrepend`, `arrayInsertAt`, `arrayDelete`, `arrayDeleteAt`, `arrayDeleteNoCase`, `arrayClear`, `arraySet`, `arraySort`, `arrayReverse`, `arrayResize` and `arraySwap` return the array itself, and so do their member forms. A call can be chained:

```boxlang
a = [ 3, 1, 2 ].append( 4 ).deleteAt( 1 ).sort( "numeric" );
println( a.toList() );
```

```text
1,2,4
```

## Members of the Array class

These members return what BoxLang's methods return. The index column says where the index starts.

| Member | Index | Result |
| --- | --- | --- |
| `get( i )` | 0 | The element |
| `getAt( i )` | 1 | The element. Index 0 or past the end is an error |
| `getFirst()`, `getLast()` | | The element. An empty array is an error |
| `indexOf( value )`, `lastIndexOf( value )` | 0 | The position, or `-1` |
| `findIndex( value )` | 1 | The position, or `0` |
| `containsAll( array )` | | Boolean |
| `add( value )` | | `true`, after appending |
| `add( i, value )` | 0 | Nothing (null), after inserting before position `i` |
| `addFirst( value )`, `addLast( value )` | | Nothing (null) |
| `addAll( array )` | | `true` |
| `remove( i )`, `removeAt( i )` | 0 | The removed element |
| `removeFirst()`, `removeLast()` | | The removed element |
| `removeIf( fn )` | | `true` when something was removed |
| `removeAll( array )`, `retainAll( array )` | | `true` when something was removed |
| `removeDuplicates()` | | A copy without the repeated values. The array does not change |
| `reversed()` | | A reversed copy |
| `subList( from, to )` | 0 | A copy of the elements from `from` up to, not including, `to` |
| `setAt( i, value )` | 1 | The array |
| `getBoxTypeName()` | | The name `Array` |

```boxlang
a = [ 3, 1, 2, 1 ];
println( a.get( 1 ) & " " & a.getAt( 1 ) );
println( a.indexOf( 1 ) & " " & a.lastIndexOf( 1 ) & " " & a.findIndex( 2 ) );
b = duplicate( a );
println( ( b.add( 7 ) ) & " " & b.toList() );
b = duplicate( a );
println( ( b.remove( 1 ) ) & " " & b.toList() );
println( a.subList( 1, 3 ).toList() );
println( a.removeDuplicates().toList() & " " & a.toList() );
```

```text
1 3
1 3 3
true 3,1,2,1,7
1 3,2,1
1,2
3,1,2 3,1,2,1
```

On a [set](sets.md), `add`, `remove`, `addAll`, `removeAll` and `retainAll` are the set's own operations.

The JVM-only members of the class are not provided: the stream and iterator methods and `asList()`. `hash()` and `bxDump()` are not available as members of an array.

## An empty array

`first()` and `last()` of an empty array, and `arrayFirst()` and `arrayLast()` without a default, are an error. With a default they return it.

```boxlang
try {
    [].first();
} catch ( any e ) {
    println( e.message );
}
println( arrayFirst( [], "none" ) );
```

```text
Cannot return first element of array; array is empty
none
```

`arrayMin()`, `arrayMax()` and `arraySum()` of an empty array are `0`, `arrayAvg()` throws `You cannot divide by zero.`, `[].pop()` is null and `[].shift()` throws unless it is given a default.
