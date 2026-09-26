# UO.Wait

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Pauses the current script for a number of milliseconds. Use between repeated state checks to avoid a busy loop.

## Exact syntax

```text
UO.Wait(WaitTimeMS:Any) -> Unit
```

## Parameters

- `WaitTimeMS` — Integer milliseconds: 1000 is one second. Use 0..2147483647. This is not steps, seconds or a server-confirmation timeout.

## Returns

Unit: no result. Call on a separate line. An elapsed delay does not prove that an item moved, a spell finished or a connection succeeded; check the required state separately.

## Behavior

- The current procedure waits while the game loop and other scripts continue. Script cancellation interrupts the wait through a cancellation token. System scheduling and handlers may extend elapsed time; exact frame timing is not guaranteed. Basic also offers Delay with Await for an asynchronous task.
- UO.Wait splits a positive duration into slices of at most 25 ms and checks UO event handlers between them. Built-in wait and sleep call the same Basic function; they service engine timers and callbacks when present but do not themselves dispatch legacy UO events. They are not fully interchangeable in a script using UO.SetEvent.
- Zero creates no real delay and is unsuitable for pacing a fast loop. Negative time is not infinite: UO.Wait clamps it to 0; wait/sleep may reject it with active callbacks, while the client bridge without them does not wait. Use only nonnegative time for portable scripts.
- [Basic.WaitUntil](API-Basic-WaitUntil) · [Basic.Timers](API-Basic-Timers) · [Delay](API-Delay)

### Internal functions: from call to result

Pauses the current script for a number of milliseconds. Use between repeated state checks to avoid a busy loop.

#### 1. WaitWithEvents

Integer milliseconds: 1000 is one second. Use 0..2147483647. This is not steps, seconds or a server-confirmation timeout.

UO.Wait splits a positive duration into slices of at most 25 ms and checks UO event handlers between them. Built-in wait and sleep call the same Basic function; they service engine timers and callbacks when present but do not themselves dispatch legacy UO events. They are not fully interchangeable in a script using UO.SetEvent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitWithEvents`.

#### 2. Wait

Integer milliseconds: 1000 is one second. Use 0..2147483647. This is not steps, seconds or a server-confirmation timeout.

UO.Wait splits a positive duration into slices of at most 25 ms and checks UO event handlers between them. Built-in wait and sleep call the same Basic function; they service engine timers and callbacks when present but do not themselves dispatch legacy UO events. They are not fully interchangeable in a script using UO.SetEvent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Wait`.

#### 3. WaitWithTimers

The current procedure waits while the game loop and other scripts continue. Script cancellation interrupts the wait through a cancellation token. System scheduling and handlers may extend elapsed time; exact frame timing is not guaranteed. Basic also offers Delay with Await for an asynchronous task.

Zero creates no real delay and is unsuitable for pacing a fast loop. Negative time is not infinite: UO.Wait clamps it to 0; wait/sleep may reject it with active callbacks, while the client bridge without them does not wait. Use only nonnegative time for portable scripts.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/Interpreter.Timers.cs`; function `WaitWithTimers`.

#### 4. Wait

Integer milliseconds: 1000 is one second. Use 0..2147483647. This is not steps, seconds or a server-confirmation timeout.

The current procedure waits while the game loop and other scripts continue. Script cancellation interrupts the wait through a cancellation token. System scheduling and handlers may extend elapsed time; exact frame timing is not guaranteed. Basic also offers Delay with Await for an asynchronous task.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Wait`.




## Examples

### UO.Wait — 1

```vb
# UO.Wait — 1
#
# Pauses the current script for a number of milliseconds. Use between repeated state checks to
# avoid a busy loop.
#
# Unit: no result. Call on a separate line. An elapsed delay does not prove that an item moved,
# a spell finished or a connection succeeded; check the required state separately.

SUB Main()
    # 250 is a quarter of a second. The following statement runs after the wait; Delay complete is
    # example text, not a returned result.

    UO.Wait(250)
    UO.Print("Delay complete")
END SUB
```

**Parameter and execution notes:**

- 250 is a quarter of a second. The following statement runs after the wait; Delay complete is example text, not a returned result.

### UO.Wait — 2

```vb
# UO.Wait — 2
#
# Pauses the current script for a number of milliseconds. Use between repeated state checks to
# avoid a busy loop.
#
# Unit: no result. Call on a separate line. An elapsed delay does not prove that an item moved,
# a spell finished or a connection succeeded; check the required state separately.

SUB Main()
    # WaitForOnline is fully defined here. Its argument 20 permits at most twenty pauses of 250 ms.
    # Connection is checked before pauses and once after the last one. The helper returns Connected
    # (1/0); the wait command returns nothing and does not connect to a server.

    RETURN WaitForOnline(20)
END SUB

SUB WaitForOnline(checks)
    WHILE checks > 0
        IF UO.Connected() THEN
            RETURN 1
        END IF
        UO.Wait(250)
        checks = checks - 1
    WEND
    RETURN UO.Connected()
END SUB
```

**Parameter and execution notes:**

- WaitForOnline is fully defined here. Its argument 20 permits at most twenty pauses of 250 ms. Connection is checked before pauses and once after the last one. The helper returns Connected (1/0); the wait command returns nothing and does not connect to a server.

### UO.Wait — 3

```vb
# UO.Wait — 3
#
# Pauses the current script for a number of milliseconds. Use between repeated state checks to
# avoid a busy loop.
#
# Unit: no result. Call on a separate line. An elapsed delay does not prove that an item moved,
# a spell finished or a connection succeeded; check the required state separately.

SUB Main()
    # The loop reads weight exactly three times. Two 500 ms pauses separate the reads; there is no
    # final pause. Output occurs on the first read and when weight changes. previous stores a value
    # for comparison; it does not set game weight.

    VAR previous = -1
    VAR checks = 0
    WHILE checks < 3
        VAR weight = UO.Weight()
        IF weight <> previous THEN
            UO.Print("Weight: " + CStr(weight))
            previous = weight
        END IF
        checks = checks + 1
        IF checks < 3 THEN
            UO.Wait(500)
        END IF
    WEND
END SUB
```

**Parameter and execution notes:**

- The loop reads weight exactly three times. Two 500 ms pauses separate the reads; there is no final pause. Output occurs on the first read and when weight changes. previous stores a value for comparison; it does not set game weight.

[Русский](API-UO-Wait) · [English](API-UO-Wait-en) · [Українська](API-UO-Wait-uk) · [Deutsch](API-UO-Wait-de) · [Français](API-UO-Wait-fr) · [Italiano](API-UO-Wait-it) · [Español](API-UO-Wait-es) · [繁體中文](API-UO-Wait-zh-tw) · [日本語](API-UO-Wait-ja) · [한국어](API-UO-Wait-ko)
