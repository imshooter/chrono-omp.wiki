Write a time as text.

```pawn
native bool:TimeFormat(Timestamp:timestamp, const format[], output[], size = sizeof (output), const zone[] = "");
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Timestamp:timestamp` | The time. |
| `const format[]` | The text, with the specifiers in [Specifiers](Specifiers). |
| `output[]` | Array for the text. |
| `size` | Size of the array. |
| `const zone[]` | The time zone, as `"UTC"`, or the zone of the server when left out. |

## Returns

- `true` when it was written.
- `false` when the format has a specifier it does not know, or there is no such zone.

## Remarks

Names of days and months are always in English. A text longer than the array is cut to fit.

## Example

```pawn
stock ShowServerTime(playerid) {
    new
        text[32]
    ;

    TimeFormat(Now(), "%H:%M on %A", text);
    SendClientMessage(playerid, -1, "It is %s.", text);
}
```

## Related

- [TimeParse](TimeParse): Read a time from text.
- [DurationFormat](DurationFormat): Write a duration as text.
