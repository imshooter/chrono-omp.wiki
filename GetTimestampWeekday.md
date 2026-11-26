The day of the week of a time.

```pawn
native GetTimestampWeekday(Timestamp:timestamp, const zone[] = "");
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Timestamp:timestamp` | The time. |
| `const zone[]` | The time zone, as `"UTC"`, or the zone of the server when left out. |

## Returns

`0` for Sunday to `6` for Saturday, or `-1` when there is no such zone.

## Example

```pawn
stock bool:IsWeekend() {
    new const
        weekday = GetTimestampWeekday(Now())
    ;

    return weekday == 0 || weekday == 6;
}
```

## Related

- [GetTimestampDate](GetTimestampDate): The date of a time.
- [GetTimestampTime](GetTimestampTime): The time of day of a time.
