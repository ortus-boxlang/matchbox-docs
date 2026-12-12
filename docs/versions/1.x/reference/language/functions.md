---
title: Functions
description: Annotations after the parameters, and getMetadata() of a function.
icon: phosphor-duotone:function
---

## Annotations

A function can carry annotations between its parameters and its body:

```boxlang
function greet( required string name, string greeting = "Hello" ) hint="Say hello" output=false {
    return greeting & ", " & name;
}
```

## getMetadata

`getMetadata()` of a function, closure or lambda returns the same struct as BoxLang:

```boxlang
m = getMetadata( greet );
println( m.name );
println( m.returnType );
println( m.annotations.keyArray().sort( "text" ).toList() );
println( m.parameters[ 1 ].name & " " & m.parameters[ 1 ].required );
println( m.parameters[ 2 ].default );
```

```text
greet
Any
hint,output
name true
Hello
```

| Key | Value |
| --- | --- |
| `name`, `nameAsKey` | The declared name. `Closure` or `Lambda` for an unnamed function |
| `access` | `public`, `private`, `package` or `remote` |
| `annotations` | A struct of the annotations after the parameters |
| `parameters` | An array of structs: `name`, `nameAsKey`, `type` (`Any` without one), `required`, `default` (null unless a literal), `annotations`, `documentation` |
| `returnType` | The declared return type. BoxLang's own types are capitalized (`string function` is `String`), any other is kept as written, and a function with none is `Any` (`any` for a closure or lambda) |
| `output` | `true` unless the function says `output=false` |
| `closure`, `lambda`, `static` | Booleans |
| `documentation` | An empty struct |

`getMetadata()` of other values, such as a class, an instance or a query, still returns only `class`.
