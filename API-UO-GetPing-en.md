# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads game-server response latency. No argument reads the latest sample; a timeout requests a fresh response.

## Exact syntax

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## Parameters

- `timeout` — timeout / timeoutMS is the wait per attempt in milliseconds, converted to Integer and clamped to zero. With 0 a request may be sent but the call does not wait; zero is not an infinite timeout.

## Returns

Integer milliseconds. >= 0 is a measurement, including valid 0 ms. -1 means unavailable: in the timed form the request could not run or no response arrived in time. NOT Boolean: 0 is not failure and -1 is not success.

## Behavior

- GetPing() sends nothing and immediately reads the latest ServerPing. An old sample does not prove the connection is healthy now. This is the last server echo measurement, not the indicator’s smoothed/fallback TCP latency or ICMP Ping(host). GetPing(timeout) waits for a new response, then reads the latest server sample.
- Waiting delays the caller, not confirmation of a game action. No reconnect or network settings change occurs. A server may ignore echo, so failure alone does not prove disconnection. Scheduling affects elapsed time; avoid probing every frame. Stopping the script interrupts the wait.
- [UO.GetPing](API-UO-GetPing-en) · [UO.CheckLag](API-UO-CheckLag-en) · [UO.IsOnline](API-UO-IsOnline-en)

### Internal functions: from call to result

Reads game-server response latency. No argument reads the latest sample; a timeout requests a fresh response.

#### 1. GetPing

timeout

GetPing() sends nothing and immediately reads the latest ServerPing. An old sample does not prove the connection is healthy now. This is the last server echo measurement, not the indicator’s smoothed/fallback TCP latency or ICMP Ping(host). GetPing(timeout) waits for a new response, then reads the latest server sample.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetPing`.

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

### GetPing — 1

```vb
# GetPing — 1
#
# Reads game-server response latency. No argument reads the latest sample; a timeout requests a
# fresh response.
#
# Integer milliseconds. >= 0 is a measurement, including valid 0 ms. -1 means unavailable: in
# the timed form the request could not run or no response arrived in time. NOT Boolean: 0 is not
# failure and -1 is not success.

SUB Main()
    # Cached read without new traffic. This example chooses a 50 or 200 ms script wait with a 250 ms
    # threshold, handling an unknown sample separately. These are example settings, not universal
    # server limits.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**Parameter and execution notes:**

- Cached read without new traffic. This example chooses a 50 or 200 ms script wait with a 250 ms threshold, handling an unknown sample separately. These are example settings, not universal server limits.

### GetPing — 2

```vb
# GetPing — 2
#
# Reads game-server response latency. No argument reads the latest sample; a timeout requests a
# fresh response.
#
# Integer milliseconds. >= 0 is a measurement, including valid 0 ms. -1 means unavailable: in
# the timed form the request could not run or no response arrived in time. NOT Boolean: 0 is not
# failure and -1 is not success.

SUB Main()
    # 1000 is the fresh-response timeout in milliseconds. -1 ends the procedure. A successful sample
    # allows a separate Hiding request; echo does not confirm that the skill succeeded.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**Parameter and execution notes:**

- 1000 is the fresh-response timeout in milliseconds. -1 ends the procedure. A successful sample allows a separate Hiding request; echo does not confirm that the skill succeeded.

### GetPing — 3

```vb
# GetPing — 3
#
# Reads game-server response latency. No argument reads the latest sample; a timeout requests a
# fresh response.
#
# Integer milliseconds. >= 0 is a measurement, including valid 0 ms. -1 means unavailable: in
# the timed form the request could not run or no response arrived in time. NOT Boolean: 0 is not
# failure and -1 is not success.

SUB Main()
    # Full MeanPing(samples, timeoutMs): three 500 ms attempts; failed samples are excluded from the
    # mean and no successes returns -1. samples is limited to 1–10; WAIT(100) spaces requests.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**Parameter and execution notes:**

- Full MeanPing(samples, timeoutMs): three 500 ms attempts; failed samples are excluded from the mean and no successes returns -1. samples is limited to 1–10; WAIT(100) spaces requests.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
