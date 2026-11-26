## The files

A release holds:

| File | Where it goes |
| --- | --- |
| `components/Chrono.dll` | The `components` folder of the server. |
| `qawno/include/chrono.inc` | The include folder of the compiler. |
| `LICENSE.txt` and `LICENSE-pawn-chrono.txt` | Anywhere, they are the licenses of the component and of the names it keeps. |

The server is 32 bit, and so is the component. Only a Windows build is available for now, and the time zones come from Windows 10 version 1903 or later.

## The include

```pawn
#include <open.mp>
#include <chrono>
```

`chrono.inc` takes the place of the include of pawn-chrono. Both give the same natives, so remove `chrono` from `pawn.legacy_plugins`.

## The first start

The server log names the zone the component keeps time in:

```
Chrono 0.1.0 keeps time in Europe/London.
```

A zone in `config.json` that does not exist is logged as an error, and the component keeps time in UTC.

## Building

Windows with Visual Studio 2022 or its Build Tools, and CMake 3.19 or later. CMake fetches the open.mp SDK and the Pawn headers.

```
cmake -S . -B build -A Win32
cmake --build build --config Release
```

The component is written to `build/Release/Chrono.dll`.
