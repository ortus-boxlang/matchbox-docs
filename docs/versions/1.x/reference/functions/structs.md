---
title: Structs
summary: Struct functions and struct member functions.
description: Struct functions and struct member functions.
icon: phosphor-duotone:brackets-curly
order: 4
---

Struct functions and struct member functions. 51 entries. This page is generated from the MatchBox source; see the [function reference index](index.md) for how to read the tables and what each gate means.

| Function | Forms | Gate | Notes |
| --- | --- | --- | --- |
| `queryStringToStruct` | `queryStringToStruct( ... )` | always | Parses a URL query string into a struct. |
| `structAppend` | `structAppend( target, source, overwrite = true )`, `struct.append( source, overwrite = true )` | always | Copies the keys of the second struct into the first, in place. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structClear` | `structClear( ... )`, `struct.clear( ... )` | always | Removes all keys. |
| `structCopy` | `structCopy( struct )`, `struct.copy()` | always | Returns a shallow copy. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structCount` | `structCount( ... )`, `struct.size( ... )` | always | Returns the number of keys. |
| `structDelete` | `structDelete( ... )`, `struct.delete( ... )` | always | Removes a key. |
| `structEach` | `structEach( struct, callback )`, `struct.each( callback )` | always | Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structEquals` | `structEquals( ... )`, `struct.equals( ... )` | always | Compares two structs by content. |
| `structEvery` | `structEvery( struct, callback )`, `struct.every( callback )` | always | Returns true when the callback is true for every entry. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structFilter` | `structFilter( struct, predicate )`, `struct.filter( predicate )` | always | Returns the entries for which the callback returns true. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structFind` | `structFind( ... )`, `struct.find( ... )` | always | Returns the value of a key. |
| `structFindKey` | `structFindKey( ... )`, `struct.findKey( ... )` | always |  |
| `structFindValue` | `structFindValue( struct, value, scope = "one" )`, `struct.findValue( value, scope = "one" )` | always | Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structGet` | `structGet( ... )` | always | Returns the value of a key. |
| `structGetMetadata` | `structGetMetadata( ... )`, `struct.getMetadata( ... )` | always |  |
| `structInsert` | `structInsert( ... )`, `struct.insert( ... )` | always | Adds a key; returns true. |
| `structIsCaseSensitive` | `structIsCaseSensitive( ... )`, `struct.isCaseSensitive( ... )` | always |  |
| `structIsEmpty` | `structIsEmpty( ... )`, `struct.isEmpty( ... )` | always | Returns true when the struct has no keys. |
| `structIsOrdered` | `structIsOrdered( ... )`, `struct.isOrdered( ... )` | always | Returns true for a struct created with structNew( "ordered" ). |
| `structKeyArray` | `structKeyArray( ... )`, `struct.getkeys( ... )`, `struct.getkeysasstrings( ... )`, `struct.keyArray( ... )` | always | Returns the keys as an array. |
| `structKeyExists` | `structKeyExists( ... )`, `struct.containskey( ... )`, `struct.exists( ... )`, `struct.keyExists( ... )` | always | Returns true when the key exists. |
| `structKeyList` | `structKeyList( struct, delimiter = "," )`, `struct.keyList( delimiter = "," )` | always | Returns the keys as a delimited list, comma by default. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structKeyTranslate` | `structKeyTranslate( ... )`, `struct.keyTranslate( ... )` | always |  |
| `structMap` | `structMap( struct, callback )`, `struct.map( callback )` | always | Returns a struct of the callback results: callback( key, value ). Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structNew` | `structNew( ... )` | always |  |
| `structNone` | `structNone( struct, callback )`, `struct.none( callback )` | always | Returns true when the callback is true for no entry. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structReduce` | `structReduce( struct, callback, initialValue )`, `struct.reduce( callback, initialValue )` | always | Folds the entries into one value: callback( accumulator, key, value ), initial value. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structSome` | `structSome( struct, callback )`, `struct.some( callback )` | always | Returns true when the callback is true for at least one entry. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structSort` | `structSort( struct, sortType = "text", sortOrder = "asc", path = "", callback = null )`, `struct.sort( sortType = "text", sortOrder = "asc", path = "", callback = null )` | always | Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `structToQueryString` | `structToQueryString( ... )`, `struct.toQueryString( ... )` | always | Builds a URL query string from the entries. |
| `structToSorted` | `structToSorted( ... )`, `struct.toSorted( ... )` | always |  |
| `structUpdate` | `structUpdate( ... )`, `struct.update( ... )` | always | Sets the value of a key. |
| `structValueArray` | `structValueArray( struct )`, `struct.valueArray()`, `struct.values()` | always | Returns the values as an array. Member form needs the prelude function kept; see "Prelude functions called as members" on the index page. |
| `struct.addAll` | `struct.addAll( ... )`, `struct.putAll( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.containsValue` | `struct.containsValue( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.get` | `struct.get( ... )`, `struct.getraw( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsArray` | `struct.getAsArray( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsBoolean` | `struct.getAsBoolean( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsDateTime` | `struct.getAsDateTime( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsNumber` | `struct.getAsNumber( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsQuery` | `struct.getAsQuery( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsString` | `struct.getAsString( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getAsStruct` | `struct.getAsStruct( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getboxtypename` | `struct.getboxtypename( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getOrDefault` | `struct.getOrDefault( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.getType` | `struct.getType( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.isSoftReferenced` | `struct.isSoftReferenced( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.put` | `struct.put( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.putIfAbsent` | `struct.putIfAbsent( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.remove` | `struct.remove( ... )` | always | Handled inside the VM; there is no global function with this name. |
| `struct.tryPutIfAbsent` | `struct.tryPutIfAbsent( ... )` | always | Handled inside the VM; there is no global function with this name. |
