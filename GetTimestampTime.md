The time of day of a time.

```pawn
native bool:GetTimestampTime(Timestamp:timestamp, &hour, &minute, &second, const zone[] = "");
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Timestamp:timestamp` | The time. |
| `&hour` | The hour, `0` to `23`. |
| `&minute` | The minute. |
| `&second` | The second. |
| `const zone[]` | The time zone, as `"UTC"`, or the zone of the server when left out. |

## Returns

- `true` when it was read.
- `false` when there is no such zone.

## Example

```pawn
stock bool:IsNight() {
    new
        hour,
        minute,
        second
    ;

    GetTimestampTime(Now(), hour, minute, second);

    return hour >= 22 || hour < 6;
}
```

## Related

- [GetTimestampDate](GetTimestampDate): The date of a time.
- [GetTimestampWeekday](GetTimestampWeekday): The day of the week of a time.
