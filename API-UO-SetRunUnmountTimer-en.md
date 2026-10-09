# UO.SetRunUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Mode: running on foot. Sets the step interval for intentional slowing or restoring standard speed. It cannot speed up movement beyond the standard cadence.

## Exact syntax

```text
UO.SetRunUnmountTimer(Value:Any) -> Unit
```

## Parameters

- `Value` — Required integer milliseconds, 200..2000. Values below 200, including zero and negative values, become 200; values above 2000 become 2000.

## Returns

Unit: no return value. Use a separate statement. Read the applied value with UO.GetRunUnmountTimer(). The setter does not confirm a movement step.

## Behavior

- Only this movement mode changes; the other three have separate timers. The command itself does not move, mount or choose walking/running.
- The client shares these settings between manual movement, map routes and scripts. Save and restore a temporary change; avoid simultaneous changes by multiple procedures.
- The server speed mode and flying also affect the selected movement mode. Obstacles, turns, server acknowledgements and connection delays can increase actual time. Missed frames do not cause accelerated catch-up packets.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

Mode: running on foot. Sets the step interval for intentional slowing or restoring standard speed. It cannot speed up movement beyond the standard cadence.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Converts Value to Integer and clamps it. SetMovementTimers passes all four intervals to the game thread. ConfigureYokoMovementTimers checks their limits again.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Converts Value to Integer and clamps it. SetMovementTimers passes all four intervals to the game thread. ConfigureYokoMovementTimers checks their limits again.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Converts Value to Integer and clamps it. SetMovementTimers passes all four intervals to the game thread. ConfigureYokoMovementTimers checks their limits again.

Project source: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; function `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk enforces the interval, queue limits and next allowed request time. A higher FPS cannot shorten this interval. The setter itself sends no movement packet.

Project source: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; function `Walk`.

PlayerMobile.Walk enforces the interval, queue limits and next allowed request time. A higher FPS cannot shorten this interval. The setter itself sends no movement packet.


## Examples

### Restore standard speed

```vb
# Restore standard speed
#
# Mode: running on foot. Sets the step interval for intentional slowing or restoring standard
# speed. It cannot speed up movement beyond the standard cadence.
#
# Unit: no return value. Use a separate statement. Read the applied value with
# UO.GetRunUnmountTimer(). The setter does not confirm a movement step.

SUB Main()
    # Value=200 milliseconds restores this mode; it does not start a route or affect the other
    # modes.

    # Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.
    UO.SetRunUnmountTimer(200)
END SUB
```

**Parameter and execution notes:**

- Value=200 milliseconds restores this mode; it does not start a route or affect the other modes.

### Temporarily slow a movement request

```vb
# Temporarily slow a movement request
#
# Mode: running on foot. Sets the step interval for intentional slowing or restoring standard
# speed. It cannot speed up movement beyond the standard cadence.
#
# Unit: no return value. Use a separate statement. Read the applied value with
# UO.GetRunUnmountTimer(). The setter does not confirm a movement step.

SUB Main()
    # Value=300 adds 100 ms. Direction=2 means east; Running=TRUE. Choose an unobstructed direction
    # and already be mounted for a mounted mode. Step returns 7 for a confirmed request or a turn
    # alone; it is not Boolean or proof of a changed cell. FINALLY restores the old interval after
    # normal completion or error handling.

    # Temporarily slow a movement request
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(300)
        # Direction=2, Running=TRUE; 7: confirmed / turn only.
        VAR result = UO.Step(2, TRUE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**Parameter and execution notes:**

- Value=300 adds 100 ms. Direction=2 means east; Running=TRUE. Choose an unobstructed direction and already be mounted for a mounted mode. Step returns 7 for a confirmed request or a turn alone; it is not Boolean or proof of a changed cell. FINALLY restores the old interval after normal completion or error handling.

### Check the lower limit

```vb
# Check the lower limit
#
# Mode: running on foot. Sets the step interval for intentional slowing or restoring standard
# speed. It cannot speed up movement beyond the standard cadence.
#
# Unit: no return value. Use a separate statement. Read the applied value with
# UO.GetRunUnmountTimer(). The setter does not confirm a movement step.

SUB Main()
    # Value=1 is clamped to 200. This example sends no movement request and restores the original
    # setting.

    # Check the lower limit
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(1)
        VAR applied = UO.GetRunUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**Parameter and execution notes:**

- Value=1 is clamped to 200. This example sends no movement request and restores the original setting.

---

[ru](API-UO-SetRunUnmountTimer) · [en](API-UO-SetRunUnmountTimer-en) · [uk](API-UO-SetRunUnmountTimer-uk) · [de](API-UO-SetRunUnmountTimer-de) · [fr](API-UO-SetRunUnmountTimer-fr) · [it](API-UO-SetRunUnmountTimer-it) · [es](API-UO-SetRunUnmountTimer-es) · [zh-tw](API-UO-SetRunUnmountTimer-zh-tw) · [ja](API-UO-SetRunUnmountTimer-ja) · [ko](API-UO-SetRunUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
