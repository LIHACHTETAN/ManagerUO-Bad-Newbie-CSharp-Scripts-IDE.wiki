# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads elapsed runtime seconds, including the fractional part. Useful for measuring durations and bounded polling.

## Exact syntax

```text
Timer() -> Decimal
```

## Parameters

No parameters.

## Returns

Decimal seconds. 399 ms produces approximately 0.399. Not Integer, Boolean, seconds since midnight or a calendar date.

## Behavior

- No parameters or overloads with arguments. Empty parentheses only read the clock; they do not wait, start a timer or send game packets.
- The origin belongs to this runtime instance. A newly started procedure can receive a new clock; do not compare values from different runs or persist them as absolute dates. Real elapsed time keeps advancing during WAIT and script pause.
- UO.Timer(): tenths of a second; Now(): milliseconds; Timer(): Decimal seconds. Use the same function for both readings. These names have this engine’s semantics, which differ from similarly named Visual Basic functions.
- No Int32 saturation. Precision depends on the monotonic stopwatch and floating-point representation; the value is not a guarantee of scheduling precision.
- This measures your own delay, not server skill/spell cooldown or successful completion. It does not make movement, spells or scripts bypass server restrictions.

### Internal functions: from call to result

Actual internal C# stages; the helper functions shown in examples are fully defined user functions, not extra runtime commands.

#### 1. Register

Register binds Timer to timeSource.SinceStart.TotalSeconds and returns Decimal.

Decimal seconds. 399 ms produces approximately 0.399. Not Integer, Boolean, seconds since midnight or a calendar date.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

RealTimeSource starts a Stopwatch when constructed. get_SinceStart returns elapsed monotonic time, independently of changes to the computer’s calendar clock. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. The origin belongs to this runtime instance. A newly started procedure can receive a new clock; do not compare values from different runs or persist them as absolute dates. Real elapsed time keeps advancing during WAIT and script pause.


## Examples

### Measure an operation’s elapsed time

```vb
# Measure an operation’s elapsed time
#
# Reads elapsed runtime seconds, including the fractional part. Useful for measuring durations
# and bounded polling.
#
# Decimal seconds. 399 ms produces approximately 0.399. Not Integer, Boolean, seconds since
# midnight or a calendar date.

SUB Main()
    # WAIT(250) requests 250 ms; real scheduling may take longer. Subtract two readings, then divide
    # by 1.0 to obtain seconds. UO.Timer has only 100 ms resolution.

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Parameter and execution notes:**

- WAIT(250) requests 250 ms; real scheduling may take longer. Subtract two readings, then divide by 1.0 to obtain seconds. UO.Timer has only 100 ms resolution.

### Wait up to roughly three seconds for an existing target request

```vb
# Wait up to roughly three seconds for an existing target request
#
# Reads elapsed runtime seconds, including the fractional part. Useful for measuring durations
# and bounded polling.
#
# Decimal seconds. 399 ms produces approximately 0.399. Not Integer, Boolean, seconds since
# midnight or a calendar date.

SUB Main()
    # The budget 3.0 uses this function’s units. WAIT(50) yields between checks. UO.Targeting checks
    # a cursor; the example neither casts nor selects a target. A cursor that never appears ends the
    # loop.
    # Polling and scheduling can extend the deadline; the final cursor status is read again.

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**Parameter and execution notes:**

- The budget 3.0 uses this function’s units. WAIT(50) yields between checks. UO.Targeting checks a cursor; the example neither casts nor selects a target. A cursor that never appears ends the loop.
- Polling and scheduling can extend the deadline; the final cursor status is read again.

### A reusable local retry interval

```vb
# A reusable local retry interval
#
# Reads elapsed runtime seconds, including the fractional part. Useful for measuring durations
# and bounded polling.
#
# Decimal seconds. 399 ms produces approximately 0.399. Not Integer, Boolean, seconds since
# midnight or a calendar date.

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) is defined below Main. interval=0.5 represents half a
    # second in this clock’s units. Negative intervals, a reversed clock and an integer clock at its
    # cap return FALSE; the lower bound is inclusive.
    # This measures your own delay, not server skill/spell cooldown or successful completion. It
    # does not make movement, spells or scripts bypass server restrictions.

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Parameter and execution notes:**

- IntervalPassed(started,current,interval) is defined below Main. interval=0.5 represents half a second in this clock’s units. Negative intervals, a reversed clock and an integer clock at its cap return FALSE; the lower bound is inclusive.
- This measures your own delay, not server skill/spell cooldown or successful completion. It does not make movement, spells or scripts bypass server restrictions.

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
