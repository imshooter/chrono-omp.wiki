The time now.

```pawn
native Timestamp:Now();
```

## Returns

The seconds since 1970-01-01 00:00:00 UTC, as `gettime` returns them, with the tag `Timestamp`.

## Example

```pawn
new
    Timestamp:gLastSave
;

stock bool:IsSaveDue() {
    return Now() - gLastSave >= Seconds:300;
}
```

## Related

- [TimeFormat](TimeFormat): Write a time as text.
- [MakeTimestamp](MakeTimestamp): The time of a date.
