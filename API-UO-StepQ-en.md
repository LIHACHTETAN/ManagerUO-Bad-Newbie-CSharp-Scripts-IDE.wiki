# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests one step through the queue; the additional form may wait for the queue to become free and to be confirmed.

## Exact syntax

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## Parameters

- `direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. The implementation applies a bitwise &7; use 0..7 for clarity.
- `run` — TRUE/1 - run request, FALSE/0 - step. Server motion delays persist; It's not a speed multiplier.
- `timeout` — Optional queue waiting time in ms. 0/negative does not wait for release; with waitForAck=TRUE and timeout=0 confirmation is expected before 10000 ms. If the value is positive, waiting for confirmation receives a separate period of the same duration.
- `queue` — Optional flag, default TRUE. FALSE sends forcePacket when requesting a step; does not override server restrictions or clear the accumulated queue.
- `waitForAck` — FALSE/absence - return the result of the statement immediately. TRUE — wait for confirmation/refusal for the sent step.

## Returns

Integer without waitForAck: 0..255 - sequence of the sent request, including valid 0; 256 - turn only; -2 - obstacle on the client; -1 - general failure/full queue/shutdown/endurance. With waitForAck=TRUE: 7 - confirmation, 5 - server failure, 4 - timeout; -1/-2/256 retain the previous meaning. The number 7 in the form without waiting is sequence, not a confirmation. Checking IF result is not sufficient.

## Behavior

- One team can rotate the character first; this does not necessarily mean moving to the next square.
- moveCheckStamina, moveExitOnDisconnect and moveOpenDoor are taken into account. Server ban and local ban are different.
- Do not repeat the command in a loop without analyzing the result and WAIT: the motion queue and server speed are limited.
- Without waiting, the command does not confirm the position change. LastStepQUsedDoor shows an attempt to open the door, not the result of the step.
- QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Register

Requests one step through the queue; the additional form may wait for the queue to become free and to be confirmed.

Registered forms:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

One team can rotate the character first; this does not necessarily mean moving to the next square.

Tested fragment C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 2. QueueStep

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `QueueStep`.

#### 3. StepControlled

QueueStep validates player, connection, direction, queue, cadence and local passability on the game thread. Each call captures its sequence’s Confirm/Deny generations and Walker before Player.Walk, then returns Result with that snapshot. Step and waiting StepControlled compare only this captured pair, not shared fields overwritten by another request; player/Walker replacement ends waiting with a general failure. Another queued command’s acknowledgement does not confirm this step. A turn without translation remains distinct.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StepControlled`.

Integer without waitForAck: 0..255 - sequence of the sent request, including valid 0; 256 - turn only; -2 - obstacle on the client; -1 - general failure/full queue/shutdown/endurance. With waitForAck=TRUE: 7 - confirmation, 5 - server failure, 4 - timeout; -1/-2/256 retain the previous meaning. The number 7 in the form without waiting is sequence, not a confirmation. Checking IF result is not sufficient.


## Examples

### Get sequence without waiting

```vb
# Get sequence without waiting
#
# Requests one step through the queue; the additional form can wait for the queue to become free and
# confirmation.
#
# Integer without waitForAck: 0..255 - sequence of the sent request, including valid 0; 256 —
# turn only; -2 - obstacle on the client; -1 - general failure/complete
# queue/cut/endurance. With waitForAck=TRUE: 7 - confirmation, 5 - server failure, 4 -
# time out; -1/-2/256 retain the previous meaning. The number 7 in the form without waiting is sequence, not
# confirmation. Checking IF result is not sufficient.

SUB Main()
    # direction=2 - E, run=FALSE. Two arguments means normal setting without waiting
    # confirmation.
    # sequence=0 is an acceptable staging success; sequence=256 means turn.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**Parameter and execution notes:**

- direction=2 - E, run=FALSE. Two arguments means normal setting without waiting for confirmation.
- sequence=0 is an acceptable staging success; sequence=256 means turn.

### Wait for confirmation

```vb
# Wait for confirmation
#
# Requests one step through the queue; the additional form can wait for the queue to become free and
# confirmation.
#
# Integer without waitForAck: 0..255 - sequence of the sent request, including valid 0; 256 —
# turn only; -2 - obstacle on the client; -1 - general failure/complete
# queue/cut/endurance. With waitForAck=TRUE: 7 - confirmation, 5 - server failure, 4 -
# time out; -1/-2/256 retain the previous meaning. The number 7 in the form without waiting is sequence, not
# confirmation. Checking IF result is not sufficient.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # Waiting for a seat and then confirmation can take up to two 1500 ms intervals. 256 requires
    # separate accounting of rotation.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**Parameter and execution notes:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- Waiting for a seat and then confirmation can take up to two 1500 ms intervals. 256 requires separate consideration of rotation.

### Separately treat the local wall

```vb
# Separately treat the local wall
#
# Requests one step through the queue; the additional form can wait for the queue to become free and
# confirmation.
#
# Integer without waitForAck: 0..255 - sequence of the sent request, including valid 0; 256 —
# turn only; -2 - obstacle on the client; -1 - general failure/complete
# queue/cut/endurance. With waitForAck=TRUE: 7 - confirmation, 5 - server failure, 4 -
# time out; -1/-2/256 retain the previous meaning. The number 7 in the form without waiting is sequence, not
# confirmation. Checking IF result is not sufficient.

SUB Main()
    # direction=6 - W, run=FALSE; timeout=0 does not wait in line; queue=FALSE requests forcePacket,
    # waitForAck=FALSE.
    # ForcePacket does not give the right to go through the wall. For -2, calculate a different route instead
    # re-sending to the same cell.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**Parameter and execution notes:**

- direction=6 - W, run=FALSE; timeout=0 does not wait in line; queue=FALSE requests forcePacket, waitForAck=FALSE.
- ForcePacket does not give the right to go through the wall. With -2, calculate a different route instead of sending it to the same square again.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
