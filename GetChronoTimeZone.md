The time zone of the server.

```pawn
native bool:GetChronoTimeZone(output[], size = sizeof (output));
```

## Parameters

| Parameter | Description |
| --- | --- |
| `output[]` | Array for the name of the zone. |
| `size` | Size of the array. |

## Returns

- `true` when it was written.
- `false` when the array has no room.

## Remarks

It writes `UTC` when the machine has no time zones.

## Example

```pawn
stock ShowTimeZone(playerid) {
    new
        zone[40]
    ;

    GetChronoTimeZone(zone);
    SendClientMessage(playerid, -1, "The server keeps time in %s.", zone);
}
```

## Related

- [SetChronoTimeZone](SetChronoTimeZone): Change the time zone of the server.
