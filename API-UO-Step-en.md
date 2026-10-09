# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests a single step/rotation and, if a step was sent, waits for server confirmation.

## Exact syntax

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## Parameters

- `Direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. The implementation applies a bitwise &7; use 0..7 for clarity.
- `Running` — TRUE/1 - run request, FALSE/0 - step. Server motion delays persist; It's not a speed multiplier.

## Returns

Integer: 7 - the step is confirmed or only a turn is performed; 5 - the server rejected the step; 4 — confirmation timed out (up to 10000 ms); 3 - step blocked by the client; 2 - queue is full; 0 - general failure, shutdown or insufficient endurance. This is not true/false: for example, a non-zero code 5 means failure.

## Behavior

- One team can rotate the character first; this does not necessarily mean moving to the next square.
- moveCheckStamina, moveExitOnDisconnect and moveOpenDoor are taken into account. Server ban and local ban are different.
- Do not repeat the command in a loop without analyzing the result and WAIT: the motion queue and server speed are limited.
- QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests a single step/rotation and, if a step was sent, waits for server confirmation.

Registered forms:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

One team can rotate the character first; this does not necessarily mean moving to the next square.

Tested fragment C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsOnline

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

moveCheckStamina, moveExitOnDisconnect and moveOpenDoor are taken into account. Server ban and local ban are different.

Tested fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsOnline`.

#### 3. OpenDoor

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Do not repeat the command in a loop without analyzing the result and WAIT: the motion queue and server speed are limited.

Tested fragment C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `OpenDoor`.

#### 4. Step

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Step`.

#### 5. QueueStep

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `QueueStep`.

Integer: 7 - the step is confirmed or only a turn is performed; 5 - the server rejected the step; 4 — confirmation timed out (up to 10000 ms); 3 - step blocked by the client; 2 - queue is full; 0 - general failure, shutdown or insufficient endurance. This is not true/false: for example, a non-zero code 5 means failure.


## Examples

### Step East

```vb
# Step East
#
# Requests a single step/rotation and, if a step was sent, waits for server confirmation.
#
# Integer: 7 - the step is confirmed or only a turn is performed; 5 - the server rejected the step; 4 —
# confirmation timed out (up to 10000 ms); 3 - step blocked by the client; 2 - queue
# overcrowded; 0 - general failure, shutdown or insufficient endurance. This is not true/false:
# for example, a non-zero code 5 means failure.

SUB Main()
    # Direction=2 - E, Running=FALSE - step.
    # The exact code 7 is checked; To confirm the movement, compare X/Y before and after.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**Parameter and execution notes:**

- Direction=2 - E, Running=FALSE - step.
- The exact code 7 is checked; To confirm the movement, compare X/Y before and after.

### Distinguish rotation from translation

```vb
# Distinguish rotation from translation
#
# Requests a single step/rotation and, if a step was sent, waits for server confirmation.
#
# Integer: 7 - the step is confirmed or only a turn is performed; 5 - the server rejected the step; 4 —
# confirmation timed out (up to 10000 ms); 3 - step blocked by the client; 2 - queue
# overcrowded; 0 - general failure, shutdown or insufficient endurance. This is not true/false:
# for example, a non-zero code 5 means failure.

SUB Main()
    # Direction=0 - N. Coordinates are read before and after the call.
    # A constant position is possible when turning or failing, so result is needed separately.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**Parameter and execution notes:**

- Direction=0 - N. Coordinates are read before and after the call.
- A constant position is possible when turning or failing, so result is needed separately.

### Handle server failure when running

```vb
# Handle server failure when running
#
# Requests a single step/rotation and, if a step was sent, waits for server confirmation.
#
# Integer: 7 - the step is confirmed or only a turn is performed; 5 - the server rejected the step; 4 —
# confirmation timed out (up to 10000 ms); 3 - step blocked by the client; 2 - queue
# overcrowded; 0 - general failure, shutdown or insufficient endurance. This is not true/false:
# for example, a non-zero code 5 means failure.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # Code 5 - server failure. WAIT=250 ms specifies a script pause and does not guarantee that the next
    # the attempt will be successful.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**Parameter and execution notes:**

- Direction=4 — S, Running=TRUE.
- Code 5 - server failure. WAIT=250 ms pauses the script and does not guarantee that the next attempt will be successful.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
