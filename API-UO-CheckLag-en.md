# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether a fresh game-server response arrives within the allotted time, for example before continuing after a network delay.

## Exact syntax

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Parameters

- `timeout` — timeout / timeoutMS is the wait per attempt in milliseconds, converted to Integer and clamped to zero. With 0 a request may be sent but the call does not wait; zero is not an infinite timeout.
- `timeoutMS` — timeout / timeoutMS is the wait per attempt in milliseconds, converted to Integer and clamped to zero. With 0 a request may be sent but the call does not wait; zero is not an infinite timeout.
- `retries` — retries is the TOTAL attempt count, not additional retries. Converted to Integer with a minimum of one. (250, 3) allows at most three 250 ms attempts; the first success ends the check.

## Returns

Integer Boolean: 1 = TRUE for a fresh response; 0 = FALSE when a request is unavailable or times out. The one-argument Any registration actually returns this Integer. Not a latency value or attempt count.

## Behavior

- CheckLag() makes one attempt with up to 10000 ms waiting. CheckLag(timeoutMS) makes one attempt with that wait. CheckLag(timeout, retries) repeats until success or the total attempt count is exhausted.
- Waiting delays the caller, not confirmation of a game action. No reconnect or network settings change occurs. A server may ignore echo, so failure alone does not prove disconnection. Scheduling affects elapsed time; avoid probing every frame. Stopping the script interrupts the wait.
- [UO.GetPing](API-UO-GetPing-en) · [UO.CheckLag](API-UO-CheckLag-en) · [UO.IsOnline](API-UO-IsOnline-en)

### Internal functions: from call to result

Checks whether a fresh game-server response arrives within the allotted time, for example before continuing after a network delay.

#### 1. CheckLag

timeout, retries

CheckLag() makes one attempt with up to 10000 ms waiting. CheckLag(timeoutMS) makes one attempt with that wait. CheckLag(timeout, retries) repeats until success or the total attempt count is exhausted.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing checks world entry and the connection on the game thread, sends a token via SendPingProbe and waits for that token’s echo generation to change, using Wait in intervals of at most 10 ms. PingReceived updates the latest ServerPing; a timeout does not fall back to an old successful sample.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing checks world entry and the connection on the game thread, sends a token via SendPingProbe and waits for that token’s echo generation to change, using Wait in intervals of at most 10 ms. PingReceived updates the latest ServerPing; a timeout does not fall back to an old successful sample.

Project source: `src/ClassicUO.Client/Network/NetStatistics.cs`; function `PingReceived`.

Waiting delays the caller, not confirmation of a game action. No reconnect or network settings change occurs. A server may ignore echo, so failure alone does not prove disconnection. Scheduling affects elapsed time; avoid probing every frame. Stopping the script interrupts the wait.


## Examples

### CheckLag — 1

```vb
# CheckLag — 1
#
# Checks whether a fresh game-server response arrives within the allotted time, for example
# before continuing after a network delay.
#
# Integer Boolean: 1 = TRUE for a fresh response; 0 = FALSE when a request is unavailable or
# times out. The one-argument Any registration actually returns this Integer. Not a latency
# value or attempt count.

SUB Main()
    # The parameterless form may wait up to ten seconds. TRUE means a fresh echo. Hiding is
    # requested separately and can still be refused by game mechanics.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Parameter and execution notes:**

- The parameterless form may wait up to ten seconds. TRUE means a fresh echo. Hiding is requested separately and can still be refused by game mechanics.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Checks whether a fresh game-server response arrives within the allotted time, for example
# before continuing after a network delay.
#
# Integer Boolean: 1 = TRUE for a fresh response; 0 = FALSE when a request is unavailable or
# times out. The one-argument Any registration actually returns this Integer. Not a latency
# value or attempt count.

SUB Main()
    # 250 is the wait per attempt and 3 is the total attempts. Success stops retries; 0 prevents the
    # following action. This is not a 250 ms latency measurement or three extra attempts.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Parameter and execution notes:**

- 250 is the wait per attempt and 3 is the total attempts. Success stops retries; 0 prevents the following action. This is not a 250 ms latency measurement or three extra attempts.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Checks whether a fresh game-server response arrives within the allotted time, for example
# before continuing after a network delay.
#
# Integer Boolean: 1 = TRUE for a fresh response; 0 = FALSE when a request is unavailable or
# times out. The one-argument Any registration actually returns this Integer. Not a latency
# value or attempt count.

SUB Main()
    # CanContinue(timeoutMs, attempts) checks UO.IsOnline and then a fresh response. FALSE and 0 are
    # interchangeable for this predicate. The 500 ms timeout and two attempts are separate inputs;
    # no automatic reconnect is started.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Parameter and execution notes:**

- CanContinue(timeoutMs, attempts) checks UO.IsOnline and then a fresh response. FALSE and 0 are interchangeable for this predicate. The 500 ms timeout and two attempts are separate inputs; no automatic reconnect is started.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
