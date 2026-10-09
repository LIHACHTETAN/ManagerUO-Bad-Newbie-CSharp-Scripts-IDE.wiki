# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Passes one step request directly to bridge.

## Exact syntax

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Parameters

- `direction` — Integer; direction & 7 gives 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Optional Integer Boolean: 0/none - walking, non-zero - running.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls bridge.Step(direction & 7, running != 0) and discards its entire 0/2/3/4/5/7 status; the public result is Unit. This is one step/turn, not a route. Step’s internal wait of up to 10000 ms remains, but the script receives no confirm/deny/timeout code.
- The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. bridge/Player.Walk itself and the server still check the movement.
- QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias calls bridge.Step(direction & 7, running != 0) and discards its entire 0/2/3/4/5/7 status; the public result is Unit. This is one step/turn, not a route. Step’s internal wait of up to 10000 ms remains, but the script receives no confirm/deny/timeout code.

ExecuteLegacyManualAlias calls bridge.Step(direction&7,running!=0), then discards the returned 1/0. This is one step, not a path to a coordinate.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Step`.

#### 3. QueueStep

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `QueueStep`.

The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. bridge/Player.Walk itself and the server still check the movement.


## Examples

### Direct call

```vb
# Direct call
#
# Passes one step request directly to bridge.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Passes one step request directly to bridge.

    # Passes one step request directly to bridge.
    UO.Specmove(0)
End Sub
```

**Parameter and execution notes:**

- Passes one step request directly to bridge.

### Explicit option

```vb
# Explicit option
#
# Passes one step request directly to bridge.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls bridge.Step(direction&7,running!=0), then discards
    # returned 1/0. This is one step, not a path to a coordinate.

    # ExecuteLegacyManualAlias calls bridge.Step(direction&7,running!=0), then discards the returned 1/0. This is one step, not a path to a coordinate.
    UO.Specmove(2, 1)
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls bridge.Step(direction&7,running!=0), then discards the returned 1/0. This is one step, not a path to a coordinate.

### Complete helper function

```vb
# Complete helper function
#
# Passes one step request directly to bridge.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The branch does not fulfill the runtime-conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from
    # UO.Step. bridge/Player.Walk itself and the server still check the movement.

    # The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. bridge/Player.Walk itself and the server still check the movement.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Parameter and execution notes:**

- The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. bridge/Player.Walk itself and the server still check the movement.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
