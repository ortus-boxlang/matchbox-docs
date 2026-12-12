---
title: Queries and data
description: Work with query objects and run SQL against configured datasources.
icon: phosphor-duotone:database
---

A query is a table of rows and named columns. You can build one in memory or obtain one from a database.

Database functions are available in native builds with datasource support, not in the browser playground.

## In-memory queries

```boxlang
people = queryNew(
    "id,name",
    "integer,varchar",
    [ [ 1, "Ann" ], [ 2, "Bob" ] ]
);

println( people.recordCount );
println( people.name[ 2 ] );

for ( person in people ) {
    println( person.id & ":" & person.name );
}
```

```text
2
Bob
1:Ann
2:Bob
```

Functions such as `queryAddRow`, `queryGetCell`, `querySetCell` and `queryColumnData` let you work with rows and columns directly. Query indexes start at 1.

### Reading a column

`query.column` is the value in the current row, as in BoxLang. A query is on its first row until a `for` loop walks it, and the loop moves `currentRow` and puts it back when it ends. Put `[ n ]` after the column to read row `n`. An assignment writes the same cell.

```boxlang
people = queryNew( "id,name", "integer,varchar", [ [ 1, "Ann" ], [ 2, "Bob" ] ] );

println( people.name );          // Ann
println( people.name[ 2 ] );     // Bob
people.name[ 2 ] = "Rob";

for ( person in people ) {
    println( people.currentRow & ":" & people.name );
}
```

```text
Ann
Bob
1:Ann
2:Rob
```

Inside a `for` loop over a query a bare name is a column of the current row too (`name` for `people.name`), as are `currentRow`, `recordCount` and `columnList`. A row the query does not have reads as an empty string. To get a whole column as an array, use `queryColumnData( people, "name" )` or `people.columnData( "name" )`, or put the bracket form first in an array function: `arrayLen( people[ "name" ] )`. `people.columnList` and `people.columnArray` give the column names, `people.toArray()` the rows as arrays and `people.toArrayOfStructs()` as structs.

A column the query does not have is an error, as in BoxLang: `people.nickname`, `people[ "nickname" ]` and `people.nickname[ 1 ]` raise `Column 'nickname' does not exist in query`. The safe forms still read it as null: `isNull( people.nickname )`, `people.nickname ?: "none"` and `people?.nickname`.

```boxlang
people = queryNew( "id,name", "integer,varchar", [ [ 1, "Ann" ], [ 2, "Bob" ], [ 3, "Cy" ] ] );
try { println( people.nickname ); } catch( any e ){ println( e.message ); }
println( people.nickname ?: "none" );
```

```text
Column 'nickname' does not exist in query
none
```

### Query functions as members

The functional members of a query run the query functions: `people.filter( fn )`, `map`, `reduce`, `each`, `some`, `every`, `none` and `sort( comparator )`, next to `slice`, `reverse`, `addRow`, `deleteRow`, `isEmpty` and the others. `len( people )` and `arrayLen( people )` are the row count.

`jsonSerialize( people )` writes an array of row structs. `jsonSerialize( people, "row" )` writes `{ "columns": [...], "data": [[...]] }` and `"column"` writes `rowCount`, `columns` and a `data` struct of columns.

### Members of the Query class

A query has the methods of BoxLang's `Query` class next to the member functions above. They return what BoxLang's methods return:

| Member | Result |
| --- | --- |
| `getColumnData( name )` | The column as an array |
| `hasColumn( name )` | Boolean |
| `getColumnIndex( name )` | The position of the column, counting from 0 |
| `findColumn( name )` | The position of the column, counting from 1, or `0` when there is no such column |
| `rowData( n )` | Row `n` as a struct (rows count from 1) |
| `addEmptyRow()`, `addRows( n )` | The new number of rows |
| `duplicate()` | A copy. Adding a row to the copy leaves the query as it was |
| `getColumn( name )` | The column as an array of its values (see below). An unknown name raises `Column 'x' does not exist in query` |
| `getRowAsStruct( n )`, `getRowAsStructRaw( n )` | Row `n` as a struct, counting from 0 (a row outside the query raises `Row index n is out of bounds for query of size s`) |
| `swapRow( a, b )` | Swaps two rows, counting from 0, and returns the query |
| `add( struct )` | Appends a row from the struct (columns it leaves out are empty) and returns `true` |
| `insertQueryAt( n, query )` | Inserts the rows of `query` at index `n`, counting from 0, and returns the query |
| `contains( v )`, `containsAll( list )` | Compare whole rows, as Java's `List` does, so a plain value is never found; `containsAll( [] )` is `true` |
| `getColumns()`, `cloneColumns()` | A struct with one key per column; each reads as the cell of the current row |
| `getMetaData()` | A struct with `recordCount`, `columnList`, `type` (`Query`), `cached` and `columnMetadata`, a struct per column with its `name`, `type` and `index` |
| `getBoxTypeName()` | The name `Query` |

```boxlang
q = queryNew( "id,name", "integer,varchar", [ [ 1, "a" ], [ 2, "b" ] ] );
println( q.getColumnData( "name" ).toList() );
println( q.getColumnIndex( "name" ) & " " & q.findColumn( "name" ) & " " & q.findColumn( "nope" ) );
println( q.rowData( 2 ).name );
copy = q.duplicate();
println( copy.addEmptyRow() & " " & copy.recordCount & " " & q.recordCount );
```

```text
a,b
1 2 0
b
3 3 2
```

`getColumn( name )` answers an array of the column's values, so `isArray`, `arrayLen`, `col[ 2 ]`, `arrayMap` and `jsonSerialize` work on it, as they do on BoxLang's `QueryColumn`. Difference from BoxLang: MatchBox hands back a copy taken at the call, so it does not follow rows added later and writing to it does not change the query.

```boxlang
names = people.getColumn( "name" );
println( isArray( names ) & " " & arrayLen( names ) & " " & names[ 2 ] );
println( jsonSerialize( names ) );
people.swapRow( 0, 2 );
println( people.add( { id: 4, name: "Di" } ) & " " & people.recordCount );
```

```text
true 3 Bob
["Ann","Bob","Cy"]
true 4
```

## Databases

Datasources, `queryExecute()`, transactions, query of queries and the query and transaction events have their own section, laid out like BoxLang's JDBC guide: [JDBC and databases](../jdbc/index.md).

- [Datasources](../jdbc/datasources.md): drivers, settings, and connecting as another user.
- [Querying](../jdbc/querying.md): options, return types, result details, timeouts and caching.
- [Transactions](../jdbc/transactions.md): `transaction { }`, savepoints and isolation.
- [Query of queries](../jdbc/query-of-queries.md): SQL over in-memory queries.
- [Events](../jdbc/events.md): the objects and data listeners receive.
