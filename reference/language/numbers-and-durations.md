---
title: Numbers and durations
description: How MatchBox does arithmetic, prints decimals and models BoxLang's Duration, and which JVM types have a Rust counterpart.
icon: phosphor-duotone:calculator
---

BoxLang on the JVM keeps every decimal as a `BigDecimal`. MatchBox keeps integers as integers and decimals as 64 bit floating point, and makes the everyday results come out the same.

## Integers

An integer that outgrows 32 bits carries on as a number, exact up to 2^53 (9007199254740992), as BoxLang's does.

```boxlang
println( 2147483647 + 1 );
println( 65536 * 65536 );
```

```text
2147483648
4294967296
```

Beyond 2^53 a number is rounded. BoxLang switches to `BigDecimal` there, and MatchBox has no big number type yet.

## Decimals

Binary floating point cannot hold 0.1, so `0.1 + 0.2` is `0.30000000000000004` in most languages. BoxLang prints `0.3`. MatchBox keeps the fast arithmetic and reads numbers at 15 significant digits where you see and compare them:

- a result that is a short decimal plus noise prints as the short decimal;
- two numbers that agree to 15 significant digits are equal, in `==`, `!=`, `<`, `<=`, `>`, `>=`, in sorting and in loop conditions;
- `int()`, `floor()`, `ceiling()`, `round()` and `fix()` look at the number as it prints.
- `int()` rounds down, as in BoxLang: `int( -1.5 )` is `-2`, the same as `floor( -1.5 )`. `fix()` is the one that cuts toward zero (`fix( -1.5 )` is `-1`).

```boxlang
println( 0.1 + 0.2 );
println( 0.1 + 0.2 == 0.3 );
println( int( 0.29 * 100 ) );
```

```text
0.3
true
29
```

Any other number prints every digit it has, so `1 / 3` prints 16 digits where BoxLang prints 34.

## Durations

`createTimeSpan( days, hours, minutes, seconds [, milliseconds] )` returns a duration, which is BoxLang's `java.time.Duration`.

```boxlang
span = createTimeSpan( 1, 2, 3, 4 );
println( span.toSeconds() );
println( span.toString() );
println( span + 1 );
```

```text
93784
PT26H3M4S
2.085463
```

As a number a duration is its days (to seven significant digits). It prints as those days with 15 decimals. Its methods are `toDays()`, `toHours()`, `toMinutes()`, `toSeconds()`, `toMillis()`, `toNanos()`, `getSeconds()`, `getNano()`, `isZero()`, `isNegative()`, `plus()`, `minus()`, `multipliedBy()`, `negated()`, `abs()`, `compareTo()`, `equals()` and `toString()` (ISO 8601).

Options that take a time accept a duration, or a plain number of seconds: `cacheTimeout`, `cacheLastAccessTimeout`, `sessionTimeout`, `applicationTimeout`, the timeout of the cache functions, and the `timespan` and `idleTime` of `bx:cache`.

## JVM types and their Rust counterparts

MatchBox values are Rust values. Where a script sees a JVM class, this is what stands behind it:

| BoxLang (JVM) | MatchBox (Rust) |
| --- | --- |
| `Integer`, `Long` | `i32`, promoted to `f64` past 32 bits |
| `BigDecimal` | `f64`, shown at 15 significant digits |
| `BigInteger` | none yet |
| `java.time.Duration` | `chrono::TimeDelta` |
| `DateTime` | `chrono::DateTime` |
| `String` | `String` |
| `Array`, `Struct` | vectors and maps in the VM heap |
| `Query` | the query object of the datasource module |

`javaCast` converts to the Java primitive types, with Java's rules; `rustCast` converts to the Rust ones, with Rust's. See [casting](type-casting.md).
