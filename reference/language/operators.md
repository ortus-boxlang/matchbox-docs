---
title: Operators
description: Arithmetic, comparison, logic, bitwise operations and null handling in BoxLang.
icon: phosphor-duotone:plus-minus
---

BoxLang provides symbolic and word operators for calculations, comparisons and control flow.

## Arithmetic and strings

| Operator | Meaning | Example | Result |
| --- | --- | --- | --- |
| `+` `-` `*` `/` | Arithmetic | `10 / 4` | `2.5` |
| `%`, `mod` | Remainder, sign follows the left operand | `-7 % 3` | `-1` |
| `\` | Integer division | `10 \ 3` | `3` |
| `^` | Power | `2 ^ 10` | `1024` |
| `&` | String concatenation | `"abc" & 1` | `abc1` |
| `+=` `-=` `*=` `/=` `%=` `&=` | Compound assignment | `x = 10; x %= 3` | `1` |
| `++` `--` | Increment and decrement | `i++` | |

Use `+` for arithmetic and `&` for joining text. Numeric strings can participate in arithmetic: `"5" + "6"` is `11`. Text that is not a number throws, so `"abc" + 1` is a `BoxCastException`, `Can't cast [abc] to a Number.`, while `"abc" & 1` is `abc1`. A null counts as `0`. Division by zero and `0 ^ -1` throw an error.

```boxlang
try { println( "abc" + 1 ); } catch ( any e ) { println( e.type & ": " & e.message ); }
println( "5" + "6" );
println( null + 1 );
println( "abc" & 1 );
```

```text
BoxCastException: Can't cast [abc] to a Number.
11
1
abc1
```

## Comparison and logic

```boxlang title="comparison.bxs"
println( 5 == 5 );
println( 5 eq 5 );
println( 5 neq 4 );
println( 5 != 4 );
println( 3 lte 3 );
println( 3 gte 4 );
println( "a" < "b" );
println( 1 is 1 );
println( "abc" contains "B" );
println( "abc" does not contain "x" );
println( true && false || true );
println( true and false );
println( true xor false );
println( 1 eqv 1 );
println( !false );
```

Output:

```text
true
true
true
true
true
false
true
true
true
true
true
false
true
true
true
```

String comparison ignores case: `"a" == "A"` is `true`. `===` behaves like `==`, which BoxLang does too.

Use `!` or `not` for negation, `&&` or `and` for conjunction, and `||` or `or` for alternatives.

## Bitwise

BoxLang spells bitwise operators with a `b` prefix.

```boxlang title="bitwise.bxs"
println( 5 b& 3 );
println( 5 b| 3 );
println( 5 b^ 3 );
println( b~ 5 );
println( 1 b<< 4 );
println( 256 b>> 4 );
println( 16 b>>> 2 );
```

Output:

```text
1
7
6
-6
16
16
4
```

Both operands must be numbers.

## castAs and instanceOf

`castAs` takes the type name as a string. Wrap it in parentheses when you combine it with other operators, because the string after `castAs` swallows what follows.

```boxlang title="cast.bxs"
println( ( 5 castAs "string" ) & "!" );
println( ( "3.5" castAs "numeric" ) + 1 );
println( "yes" castAs "boolean" );
println( "a" instanceOf "string" );
println( 1 instanceOf "numeric" );
println( { } instanceOf "struct" );
println( [ ] instanceOf "array" );
println( ( x => x ) instanceOf "function" );
println( 1 instanceOf "string" );
```

Output:

```text
5!
4.5
true
true
true
true
true
true
false
```

- `"abc" castAs "numeric"` throws `BoxCastException: Could not cast object [abc] to type [numeric]`.
- `7.9 castAs "integer"` throws a `BoxCastException`. BoxLang does too.
- `x castAs string` without quotes fails.
- `setValue instanceOf "set"` is `false` for a [set](sets.md).

## Elvis, ternary and safe navigation

```boxlang title="null-operators.bxs"
n = null;
println( n ?: "was null" );
println( "" ?: "not used" );
println( 5 > 3 ? "yes" : "no" );

s = { a: { b: 2 } };
println( s?.a?.b );
println( s.missing?.deeper ?: "safe" );
println( isNull( n?.a ) );
```

Output:

```text
was null

yes
2
safe
true
```

`?:` only replaces null. An empty string passes through, so the second line prints an empty line.

A `?.` guards only the step it is on. `n?.a.b` with `n` null throws `Cannot dereference key [b] on a null object`, as in BoxLang. Write `n?.a?.b`.

The first name of a `?:`, `isNull()` or `?.` chain may be undefined: `missing ?: "x"` is `x`. See [undefined variables](scopes.md#undefined-variables). A missing struct key is safe in `?:` and `isNull()` too: `s.nope ?: "x"`.

For sets and ranges see [sets](sets.md) and [destructuring, spread and ranges](destructuring-spread-ranges.md).
