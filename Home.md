> [!NOTE]
> Chrono is experimental and already runs in production. Its natives may still change from one version to the next. It was made with Claude Opus 5.5, a model by [Anthropic](https://www.anthropic.com).

Chrono is an open.mp component, and a plugin of SA-MP 0.3.7, for dates and times. It keeps timestamps and durations apart with a tag for each unit, writes and reads them in any time zone, and counts months and years as the calendar does. It takes the place of the [pawn-chrono](https://github.com/Southclaws/pawn-chrono) plugin with the same names, and every call is faster.

This wiki describes version 0.3.0.

## Guides

- [Installation](Installation): the files of a release for open.mp and SA-MP, and the first start.
- [Configuration](Configuration): the time zone of the server, in `config.json` or on SA-MP in `scriptfiles/chrono/config.cfg`, and the zone of a call.
- [Timestamps](Timestamps): the tags, the operators and the constants.
- [Times](Times): writing a time as text and reading it back.
- [Durations](Durations): reading durations from text and writing them.
- [Calendar](Calendar): dates, days of the week, months and years.
- [Coming from pawn-chrono](Coming-from-pawn-chrono): what changes for a script written for the plugin.
- [Performance](Performance): what each call costs, beside pawn-chrono.

## Reference

- [Functions](Functions): every native, by subject.
- [Specifiers](Specifiers): what each `%` writes and reads.

## A first script

Tells a player when their membership ends.

```pawn
#include <open.mp>
#include <chrono>

public OnPlayerConnect(playerid) {
    new const
        Timestamp:expiry = Now() + Days:30
    ;

    new
        date[32],
        left[48]
    ;

    TimeFormat(expiry, "%d %B %Y at %H:%M", date);
    DurationFormat(expiry - Now(), left);
    SendClientMessage(playerid, -1, "Your membership ends on %s, in %s.", date, left);

    return 1;
}
```
