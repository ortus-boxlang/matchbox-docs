---
title: Casting with javaCast and rustCast
description: Convert a value to a named primitive type with BoxLang's javaCast or MatchBox's rustCast.
icon: phosphor-duotone:arrows-clockwise
---

`javaCast( type, value )` is BoxLang's function and works in MatchBox. `rustCast( type, value )` is its Rust counterpart. MatchBox values are Rust values, so `javaCast` is a polyfill: it takes Java's type names and applies BoxLang's rules on top of Rust's conversions.

## javaCast

```boxlang
println( javaCast( "int", 3.9 ) );    // 3
println( javaCast( "byte", 200 ) );   // -56
```

```text
3
-56
```

- `int`, `long` and `short` truncate a fraction and fail with a `BoxCastException` when the value is out of range for the type.
- `byte` wraps, like Java's `(byte)`.
- A `null` stays `null`.

## rustCast

`rustCast` follows Rust's `as` operator. Integers wrap to the width of the target, a fraction saturates, `NaN` becomes 0, and text is parsed.

```boxlang
println( rustCast( "u8", 300 ) );     // 44
println( rustCast( "u8", -1.5 ) );    // 0
println( rustCast( "i8", 200 ) );     // -56
println( rustCast( "u8", "12" ) );    // 12
```

```text
44
0
-56
12
```

The types, matched ignoring case, are `i8`, `i16`, `i32`, `i64` and `isize`, `u8`, `u16`, `u32`, `u64` and `usize`, `f32`, `f64`, `bool`, `char`, `String` and `str`, and `()` or `null` for nothing.

`BigInteger` and `BigDecimal` are 64 bit floating point values in MatchBox, so `javaCast` to them keeps no more than 53 bits of precision.
