Change the time zone of the server.

```pawn
native bool:SetChronoTimeZone(const zone[]);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `const zone[]` | The zone, as `"Europe/London"`, or the zone of the machine when empty. |

## Returns

- `true` when it was changed.
- `false` when there is no such zone.

## Remarks

It takes the place of `chrono.time_zone` in `config.json` for every script, until the server restarts.

## Example

```pawn
public OnGameModeInit() {
    SetChronoTimeZone("America/New_York");

    return 1;
}
```

## Related

- [GetChronoTimeZone](GetChronoTimeZone): The time zone of the server.
