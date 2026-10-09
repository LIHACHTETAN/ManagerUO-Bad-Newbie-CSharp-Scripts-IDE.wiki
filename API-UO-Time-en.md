# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the computer’s local time of day as HHMMSS. Useful for choosing a schedule window, not measuring elapsed time.

## Exact syntax

```text
UO.Time() -> Integer
```

## Parameters

No parameters.

## Returns

Integer HHMMSS, 0..235959 with valid minute/second fields. 07:29:35 -> 72935; midnight -> 0, which is a valid time rather than an error or FALSE flag.

## Behavior

- No parameters or overloads with arguments. Empty parentheses only read the clock; they do not wait, start a timer or send game packets.
- RealTimeSource.Now reads DateTime.Now: the computer’s local date/time, not UTC, shard time or the in-game clock. Time zone, daylight-saving and manual clock changes can affect it. Each call captures its own instant.
- The integer does not preserve leading zeroes or contain milliseconds. 13:00:00 minus 12:59:59 numerically gives 4041, although only one second passed. At midnight the value returns to zero.
- Do not subtract calendar encodings to measure a delay. Use Timer() and subtract two readings from the same run. Calendar changes may move backwards.

### Internal functions: from call to result

Actual internal C# stages; the helper functions shown in examples are fully defined user functions, not extra runtime commands.

#### 1. Time

Time captures timeSource.Now once and calculates Hour * 10000 + Minute * 100 + Second.

Integer HHMMSS, 0..235959 with valid minute/second fields. 07:29:35 -> 72935; midnight -> 0, which is a valid time rather than an error or FALSE flag.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Time`.

RealTimeSource.Now reads DateTime.Now: the computer’s local date/time, not UTC, shard time or the in-game clock. Time zone, daylight-saving and manual clock changes can affect it. Each call captures its own instant. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. The integer does not preserve leading zeroes or contain milliseconds. 13:00:00 minus 12:59:59 numerically gives 4041, although only one second passed. At midnight the value returns to zero.


## Examples

### Show the separate clock fields

```vb
# Show the separate clock fields
#
# Reads the computer’s local time of day as HHMMSS. Useful for choosing a schedule window, not
# measuring elapsed time.
#
# Integer HHMMSS, 0..235959 with valid minute/second fields. 07:29:35 -> 72935; midnight -> 0,
# which is a valid time rather than an error or FALSE flag.

SUB Main()
    # stamp is read once to avoid mixing different seconds. Int(stamp/10000) gives hours;
    # Int(stamp/100) MOD 100 gives minutes; MOD 100 gives seconds. This simple display does not pad
    # fields with zeroes.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**Parameter and execution notes:**

- stamp is read once to avoid mixing different seconds. Int(stamp/10000) gives hours; Int(stamp/100) MOD 100 gives minutes; MOD 100 gives seconds. This simple display does not pad fields with zeroes.

### Allow a batch only in an evening window

```vb
# Allow a batch only in an evening window
#
# Reads the computer’s local time of day as HHMMSS. Useful for choosing a schedule window, not
# measuring elapsed time.
#
# Integer HHMMSS, 0..235959 with valid minute/second fields. 07:29:35 -> 72935; midnight -> 0,
# which is a valid time rather than an error or FALSE flag.

SUB Main()
    # 180000 means 18:00:00 inclusive; 220000 means 22:00:00 exclusive. A single reading decides
    # whether Main continues; no schedule is registered and no batch starts automatically.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**Parameter and execution notes:**

- 180000 means 18:00:00 inclusive; 220000 means 22:00:00 exclusive. A single reading decides whether Main continues; no schedule is registered and no batch starts automatically.

### Handle a window crossing midnight

```vb
# Handle a window crossing midnight
#
# Reads the computer’s local time of day as HHMMSS. Useful for choosing a schedule window, not
# measuring elapsed time.
#
# Integer HHMMSS, 0..235959 with valid minute/second fields. 07:29:35 -> 72935; midnight -> 0,
# which is a valid time rather than an error or FALSE flag.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) accepts valid HHMMSS values. 230000..20000 means 23:00
    # inclusive until 02:00 exclusive, so OR handles midnight. Equal bounds mean an empty window.
    # Main returns during the quiet period; the helper is fully supplied.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**Parameter and execution notes:**

- ClockInWindow(stamp,first,last) accepts valid HHMMSS values. 230000..20000 means 23:00 inclusive until 02:00 exclusive, so OR handles midnight. Equal bounds mean an empty window. Main returns during the quiet period; the helper is fully supplied.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
