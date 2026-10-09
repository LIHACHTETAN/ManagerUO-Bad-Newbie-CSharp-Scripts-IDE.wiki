# Now

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads elapsed runtime milliseconds for short local timeouts. In this engine Now() is not a calendar date.

## Exact syntax

```text
Now() -> Integer
```

## Parameters

No parameters.

## Returns

Integer 0..2147483647 milliseconds. 399 ms produces 399. This is a clock reading, not Boolean or a date.

## Behavior

- No parameters or overloads with arguments. Empty parentheses only read the clock; they do not wait, start a timer or send game packets.
- The origin belongs to this runtime instance. A newly started procedure can receive a new clock; do not compare values from different runs or persist them as absolute dates. Real elapsed time keeps advancing during WAIT and script pause.
- UO.Timer(): tenths of a second; Now(): milliseconds; Timer(): Decimal seconds. Use the same function for both readings. These names have this engine’s semantics, which differ from similarly named Visual Basic functions.
- Fractional milliseconds are truncated. At 2147483647 the value saturates, rather than wrapping, after about 24.85 days.
- This measures your own delay, not server skill/spell cooldown or successful completion. It does not make movement, spells or scripts bypass server restrictions.

### Internal functions: from call to result

Actual internal C# stages; the helper functions shown in examples are fully defined user functions, not extra runtime commands.

#### 1. Now

floor(max(0, min(2147483647, elapsedMilliseconds))).

Integer 0..2147483647 milliseconds. 399 ms produces 399. This is a clock reading, not Boolean or a date.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Now`.

RealTimeSource starts a Stopwatch when constructed. get_SinceStart returns elapsed monotonic time, independently of changes to the computer’s calendar clock. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. The origin belongs to this runtime instance. A newly started procedure can receive a new clock; do not compare values from different runs or persist them as absolute dates. Real elapsed time keeps advancing during WAIT and script pause.


## Examples

### Measure an operation’s elapsed time

```vb
# Measure an operation’s elapsed time
#
# Reads elapsed runtime milliseconds for short local timeouts. In this engine Now() is not a
# calendar date.
#
# Integer 0..2147483647 milliseconds. 399 ms produces 399. This is a clock reading, not Boolean
# or a date.

SUB Main()
    # WAIT(250) requests 250 ms; real scheduling may take longer. Subtract two readings, then divide
    # by 1000.0 to obtain seconds. UO.Timer has only 100 ms resolution.

    VAR started = Now()
    WAIT(250)
    VAR elapsed = Now() - started
    VAR seconds = elapsed / 1000.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Parameter and execution notes:**

- WAIT(250) requests 250 ms; real scheduling may take longer. Subtract two readings, then divide by 1000.0 to obtain seconds. UO.Timer has only 100 ms resolution.

### Wait up to roughly three seconds for an existing target request

```vb
# Wait up to roughly three seconds for an existing target request
#
# Reads elapsed runtime milliseconds for short local timeouts. In this engine Now() is not a
# calendar date.
#
# Integer 0..2147483647 milliseconds. 399 ms produces 399. This is a clock reading, not Boolean
# or a date.

SUB Main()
    # The budget 3000 uses this function’s units. WAIT(50) yields between checks. UO.Targeting
    # checks a cursor; the example neither casts nor selects a target. A cursor that never appears
    # ends the loop.
    # The extra saturation check exits even if the integer clock has reached its limit. The final
    # status is read again; a cursor can change between reads.

    VAR started = Now()
    WHILE Now() - started < 3000 AND NOT UO.Targeting()
        IF Now() >= 2147483647 THEN
            EXIT WHILE
        END IF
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

- The budget 3000 uses this function’s units. WAIT(50) yields between checks. UO.Targeting checks a cursor; the example neither casts nor selects a target. A cursor that never appears ends the loop.
- The extra saturation check exits even if the integer clock has reached its limit. The final status is read again; a cursor can change between reads.

### A reusable local retry interval

```vb
# A reusable local retry interval
#
# Reads elapsed runtime milliseconds for short local timeouts. In this engine Now() is not a
# calendar date.
#
# Integer 0..2147483647 milliseconds. 399 ms produces 399. This is a clock reading, not Boolean
# or a date.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) is defined below Main. interval=500 represents half a
    # second in this clock’s units. Negative intervals, a reversed clock and an integer clock at its
    # cap return FALSE; the lower bound is inclusive.
    # This measures your own delay, not server skill/spell cooldown or successful completion. It
    # does not make movement, spells or scripts bypass server restrictions.

    VAR started = Now()
    WAIT(500)
    VAR ready = IntervalPassed(started, Now(), 500)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Parameter and execution notes:**

- IntervalPassed(started,current,interval) is defined below Main. interval=500 represents half a second in this clock’s units. Negative intervals, a reversed clock and an integer clock at its cap return FALSE; the lower bound is inclusive.
- This measures your own delay, not server skill/spell cooldown or successful completion. It does not make movement, spells or scripts bypass server restrictions.

---

[ru](API-Now) · [en](API-Now-en) · [uk](API-Now-uk) · [de](API-Now-de) · [fr](API-Now-fr) · [it](API-Now-it) · [es](API-Now-es) · [zh-tw](API-Now-zh-tw) · [ja](API-Now-ja) · [ko](API-Now-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
