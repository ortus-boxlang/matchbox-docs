---
title: Dates
description: How isDate, parseDateTime and the date functions read text, as BoxLang does.
icon: phosphor-duotone:calendar
---

`isDate()`, `parseDateTime()` and every date function that takes text read it the way BoxLang does.

## A day past the end of the month

A day that is too large for its month moves to the last day of that month, so `2024-02-30` is a date and reads as 29 February. A day above 31 or a month above 12 is not a date.

```boxlang
println( isDate( "2024-02-30" ) );
println( dateFormat( parseDateTime( "2024-02-30" ), "yyyy-MM-dd" ) );
println( isDate( "2024-02-32" ) );
```

```text
true
2024-02-29
false
```

This holds for `yyyy-mm-dd`, `yyyy/mm/dd`, `m/d/yyyy`, `d/m/yyyy` (when the first number cannot be a month), `Feb 30, 2024`, `30 Feb 2024`, `{ts '2024-02-30 10:00:00'}` and `{d '2024-02-30'}`.

## Other rules

- White space around the text is ignored.
- Hour `24` is midnight of the next day: `2024-02-29 24:00:00` is 1 March.
- `Feb 5, 2024 10:00 AM` and `2/5/2024 10:00 PM` parse.
- `12/2025` is the first of December 2025. `12/25`, `1/2025`, `Mar 2024`, `1:5` and year 0 are not dates.
- A weekday has to belong to its date: `Mon, 05 Feb 2024 10:00:00 GMT` is a date, `Tue, 01 Jan 2024 10:00:00 GMT` is not, because 1 January 2024 was a Monday.

Text that is not a date fails with `Can't cast [text] to a DateTime.`; see [Error handling](error-handling.md).

A time with no date, such as `10:00:00`, is read with the year 1970. BoxLang gives it a different, very large year.
