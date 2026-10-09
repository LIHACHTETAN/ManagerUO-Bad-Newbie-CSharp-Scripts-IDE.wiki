# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the computer’s local calendar date as YYMMDD. Use it for a daily batch label or to notice a date change.

## Exact syntax

```text
UO.Date() -> Integer
```

## Parameters

No parameters.

## Returns

Integer YYMMDD: 2026-09-30 -> 260930. No separators or preserved leading zeroes. It is not an elapsed duration, Unix timestamp or TRUE/FALSE.

## Behavior

- No parameters or overloads with arguments. Empty parentheses only read the clock; they do not wait, start a timer or send game packets.
- RealTimeSource.Now reads DateTime.Now: the computer’s local date/time, not UTC, shard time or the in-game clock. Time zone, daylight-saving and manual clock changes can affect it. Each call captures its own instant.
- Only the last two year digits are kept: 2000-01-01 and 2100-01-01 both produce 101. The number is not a unique date across centuries. Separate Date and Time calls can straddle midnight.
- Do not subtract calendar encodings to measure a delay. Use Timer() and subtract two readings from the same run. Calendar changes may move backwards.

### Internal functions: from call to result

Actual internal C# stages; the helper functions shown in examples are fully defined user functions, not extra runtime commands.

#### 1. Date

Date captures timeSource.Now once and calculates (Year % 100) * 10000 + Month * 100 + Day.

Integer YYMMDD: 2026-09-30 -> 260930. No separators or preserved leading zeroes. It is not an elapsed duration, Unix timestamp or TRUE/FALSE.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Date`.

RealTimeSource.Now reads DateTime.Now: the computer’s local date/time, not UTC, shard time or the in-game clock. Time zone, daylight-saving and manual clock changes can affect it. Each call captures its own instant. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Only the last two year digits are kept: 2000-01-01 and 2100-01-01 both produce 101. The number is not a unique date across centuries. Separate Date and Time calls can straddle midnight.


## Examples

### Label a daily harvest batch

```vb
# Label a daily harvest batch
#
# Reads the computer’s local calendar date as YYMMDD. Use it for a daily batch label or to
# notice a date change.
#
# Integer YYMMDD: 2026-09-30 -> 260930. No separators or preserved leading zeroes. It is not an
# elapsed duration, Unix timestamp or TRUE/FALSE.

SUB Main()
    # The zero-argument call is saved once; sessionLabel is a String such as harvest-260930. Print
    # displays a label only; no file is created and no harvesting starts.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**Parameter and execution notes:**

- The zero-argument call is saved once; sessionLabel is a String such as harvest-260930. Print displays a label only; no file is created and no harvesting starts.

### End a batch when the local day changes

```vb
# End a batch when the local day changes
#
# Reads the computer’s local calendar date as YYMMDD. Use it for a daily batch label or to
# notice a date change.
#
# Integer YYMMDD: 2026-09-30 -> 260930. No separators or preserved leading zeroes. It is not an
# elapsed duration, Unix timestamp or TRUE/FALSE.

SUB Main()
    # originalDate holds the starting date. Timer limits observation to 60 seconds; WAIT(1000)
    # checks about once per second. A change ends Main. It does not run forever waiting for midnight
    # or claim that a server day changed.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**Parameter and execution notes:**

- originalDate holds the starting date. Timer limits observation to 60 seconds; WAIT(1000) checks about once per second. A change ends Main. It does not run forever waiting for midnight or claim that a server day changed.

### Extract year, month and day

```vb
# Extract year, month and day
#
# Reads the computer’s local calendar date as YYMMDD. Use it for a daily batch label or to
# notice a date change.
#
# Integer YYMMDD: 2026-09-30 -> 260930. No separators or preserved leading zeroes. It is not an
# elapsed duration, Unix timestamp or TRUE/FALSE.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) is fully defined: integer division and MOD 100 extract the month. day
    # extracts the last two digits; shortYear is not the full year. For 260930 the parts are 26, 9,
    # 30.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**Parameter and execution notes:**

- MonthPart(stamp) is fully defined: integer division and MOD 100 extract the month. day extracts the last two digits; shortYear is not the full year. For 260930 the parts are 26, 9, 30.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
