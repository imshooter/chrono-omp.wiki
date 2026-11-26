The date of a time.

```pawn
native bool:GetTimestampDate(Timestamp:timestamp, &year, &month, &day, const zone[] = "");
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Timestamp:timestamp` | The time. |
| `&year` | The year. |
| `&month` | The month, `1` to `12`. |
| `&day` | The day of the month. |
| `const zone[]` | The time zone, as `"UTC"`, or the zone of the server when left out. |

## Returns

- `true` when it was read.
- `false` when there is no such zone.

## Example

```pawn
stock bool:IsNewYearsDay() {
    new
        year,
        month,
        day
    ;

    GetTimestampDate(Now(), year, month, day);

    return month == 1 && day == 1;
}
```

## Related

- [GetTimestampTime](GetTimestampTime): The time of day of a time.
- [GetTimestampWeekday](GetTimestampWeekday): The day of the week of a time.
- [MakeTimestamp](MakeTimestamp): The time of a date.
