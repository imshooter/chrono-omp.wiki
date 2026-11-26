Chrono keeps the names, tags, constants and specifier defines of pawn-chrono, so a script compiles as it is, and a script built against pawn-chrono runs on the component.

## What changes

- [TimeParse](TimeParse) and [DurationParse](DurationParse) return `true` when they read the text, where pawn-chrono returned `0`.
- [TimeFormat](TimeFormat) writes in the zone of the server, where pawn-chrono always wrote UTC. Pass `"UTC"` to keep the old text, which `ISO8601_FULL_UTC` needs.
- [DurationFormat](DurationFormat) clears its array before writing, and writes `1 hour` for exactly an hour, where pawn-chrono wrote `60 minutes`. pawn-chrono also wrote before the array for a duration of zero.
- `DayInHours` is `24`. pawn-chrono had `12`, so its `WeekInHours`, `MonthInHours` and `YearInHours` were half of what they are now.
- `MonthInMilliseconds` is gone, as a month of milliseconds does not fit a cell.

With pawn-chrono:

```pawn
if (TimeParse(text, ISO8601_DATE, date) == 0) {
}
```

With Chrono:

```pawn
if (TimeParse(text, ISO8601_DATE, date)) {
}
```

## What is new

- A zone for every call that reads or writes a date, and [SetChronoTimeZone](SetChronoTimeZone) for the server.
- [GetTimestampDate](GetTimestampDate), [GetTimestampTime](GetTimestampTime), [GetTimestampWeekday](GetTimestampWeekday) and [MakeTimestamp](MakeTimestamp).
- [AddTimestampMonths](AddTimestampMonths), and operators with `Weeks`, `Months` and `Years`.
- [DurationParseSeconds](DurationParseSeconds), weeks and years in [DurationParse](DurationParse), and formats for [DurationFormat](DurationFormat).
