# UO.GetRunUnMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Mode: running on foot. Reads the configured step interval in milliseconds. Save it before temporarily slowing this mode down.

## Exact syntax

```text
UO.GetRunUnMountTimer() -> Any
```

## Parameters

No parameters.

## Returns

Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a serial or a measured server response time. No arguments.

## Behavior

- Only this movement mode changes; the other three have separate timers. The command itself does not move, mount or choose walking/running.
- The client shares these settings between manual movement, map routes and scripts. Save and restore a temporary change; avoid simultaneous changes by multiple procedures.
- The server speed mode and flying also affect the selected movement mode. Obstacles, turns, server acknowledgements and connection delays can increase actual time. Missed frames do not cause accelerated catch-up packets.

### Internal functions: from call to result

Mode: running on foot. Reads the configured step interval in milliseconds. Save it before temporarily slowing this mode down.

#### 1. ExecuteClientApiCompatibility

state.RunUnmountTimer

Reads the matching state property; no packets or waiting. State restoration also enforces the minimum.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

PlayerMobile.Walk enforces the interval, queue limits and next allowed request time. A higher FPS cannot shorten this interval. The setter itself sends no movement packet.


## Examples

### Read the current interval

```vb
# Read the current interval
#
# Mode: running on foot. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # No arguments. delayMs is the configured interval for this mode only.

    # No arguments. delayMs is the configured interval for this mode only.
    VAR delayMs = UO.GetRunUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Parameter and execution notes:**

- No arguments. delayMs is the configured interval for this mode only.

### Estimate five steps

```vb
# Estimate five steps
#
# Mode: running on foot. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # steps=5 is a local example variable. The product estimates only the delay contribution, not a
    # guaranteed arrival time or a route timeout.

    # steps=5 is a local example variable. The product estimates only the delay contribution, not a guaranteed arrival time or a route timeout.
    VAR steps = 5
    VAR delayMs = UO.GetRunUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**Parameter and execution notes:**

- steps=5 is a local example variable. The product estimates only the delay contribution, not a guaranteed arrival time or a route timeout.

### Restore standard speed

```vb
# Restore standard speed
#
# Mode: running on foot. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # Value=200 milliseconds restores this mode; it does not start a route or affect the other
    # modes.

    # Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.
    VAR previous = UO.GetRunUnmountTimer()
    IF previous > 200 THEN
        UO.SetRunUnmountTimer(200)
    END IF
END SUB
```

**Parameter and execution notes:**

- Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.

---

[ru](API-UO-GetRunUnMountTimer) · [en](API-UO-GetRunUnMountTimer-en) · [uk](API-UO-GetRunUnMountTimer-uk) · [de](API-UO-GetRunUnMountTimer-de) · [fr](API-UO-GetRunUnMountTimer-fr) · [it](API-UO-GetRunUnMountTimer-it) · [es](API-UO-GetRunUnMountTimer-es) · [zh-tw](API-UO-GetRunUnMountTimer-zh-tw) · [ja](API-UO-GetRunUnMountTimer-ja) · [ko](API-UO-GetRunUnMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
