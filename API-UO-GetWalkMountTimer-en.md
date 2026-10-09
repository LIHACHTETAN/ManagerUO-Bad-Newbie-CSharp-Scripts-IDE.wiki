# UO.GetWalkMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Mode: mounted walking. Reads the configured step interval in milliseconds. Save it before temporarily slowing this mode down.

## Exact syntax

```text
UO.GetWalkMountTimer() -> Any
```

## Parameters

No parameters.

## Returns

Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a serial or a measured server response time. No arguments.

## Behavior

- Only this movement mode changes; the other three have separate timers. The command itself does not move, mount or choose walking/running.
- The client shares these settings between manual movement, map routes and scripts. Save and restore a temporary change; avoid simultaneous changes by multiple procedures.
- The server speed mode and flying also affect the selected movement mode. Obstacles, turns, server acknowledgements and connection delays can increase actual time. Missed frames do not cause accelerated catch-up packets.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

Mode: mounted walking. Reads the configured step interval in milliseconds. Save it before temporarily slowing this mode down.

#### 1. ExecuteClientApiCompatibility

state.WalkMountTimer

Reads the matching state property; no packets or waiting. State restoration also enforces the minimum.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

PlayerMobile.Walk enforces the interval, queue limits and next allowed request time. A higher FPS cannot shorten this interval. The setter itself sends no movement packet.


## Examples

### Read the current interval

```vb
# Read the current interval
#
# Mode: mounted walking. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # No arguments. delayMs is the configured interval for this mode only.

    # No arguments. delayMs is the configured interval for this mode only.
    VAR delayMs = UO.GetWalkMountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Parameter and execution notes:**

- No arguments. delayMs is the configured interval for this mode only.

### Estimate five steps

```vb
# Estimate five steps
#
# Mode: mounted walking. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # steps=5 is a local example variable. The product estimates only the delay contribution, not a
    # guaranteed arrival time or a route timeout.

    # steps=5 is a local example variable. The product estimates only the delay contribution, not a guaranteed arrival time or a route timeout.
    VAR steps = 5
    VAR delayMs = UO.GetWalkMountTimer()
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
# Mode: mounted walking. Reads the configured step interval in milliseconds. Save it before
# temporarily slowing this mode down.
#
# Integer: 200..2000 milliseconds, default 200. A configured delay, not Boolean, ping, FPS, a
# serial or a measured server response time. No arguments.

SUB Main()
    # Value=200 milliseconds restores this mode; it does not start a route or affect the other
    # modes.

    # Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.
    VAR previous = UO.GetWalkMountTimer()
    IF previous > 200 THEN
        UO.SetWalkMountTimer(200)
    END IF
END SUB
```

**Parameter and execution notes:**

- Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.

---

[ru](API-UO-GetWalkMountTimer) · [en](API-UO-GetWalkMountTimer-en) · [uk](API-UO-GetWalkMountTimer-uk) · [de](API-UO-GetWalkMountTimer-de) · [fr](API-UO-GetWalkMountTimer-fr) · [it](API-UO-GetWalkMountTimer-it) · [es](API-UO-GetWalkMountTimer-es) · [zh-tw](API-UO-GetWalkMountTimer-zh-tw) · [ja](API-UO-GetWalkMountTimer-ja) · [ko](API-UO-GetWalkMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
