# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads if there is an automatic route or character steps that have not yet been completed.

## Exact syntax

```text
UO.Move() -> Integer
```

## Parameters

No parameters.

## Returns

Integer 1 - Pathfinder is active or steps remain in the character animation queue; 0 - both are missing or the character is not loaded. This is not the number of steps, the result of reaching a previous goal, or a sign of holding the mouse.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The command only reads the state. If the result is non-zero, the compatible timer TicksAnim is updated. Steps requested by mouse/keys are also counted while they remain in the queue.
- To stop the automatic route, use MoverStop. MoveOff controls other, keyboard steps.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Move

Reads if there is an automatic route or character steps that have not yet been completed.

Registered forms:
```text
UO.Move() -> Integer
```

The command only reads the state. If the result is non-zero, the compatible timer TicksAnim is updated. Steps requested by mouse/keys are also counted while they remain in the queue.

Tested fragment C#:
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Move`.

#### 2. Move

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

To stop the automatic route, use MoverStop. MoveOff controls other, keyboard steps.

Tested fragment C#:
```csharp
public int Move() => IsMoving();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Move`.

Integer 1 - Pathfinder is active or steps remain in the character animation queue; 0 - both are missing or the character is not loaded. This is not the number of steps, the result of reaching a previous goal, or a sign of holding the mouse.


## Examples

### Show status

```vb
# Show status
#
# Reads if there is an automatic route or character steps that have not yet been completed.
#
# Integer 1 - Pathfinder is active or steps remain in the character animation queue; 0 - both
# are missing or the character is not loaded. This is not the number of steps, not the result of achieving the previous
# targets and not a sign of mouse holding.

SUB Main()
    # There are no arguments.
    # 0 does not prove that the goal was achieved: the route could have been cancelled.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- 0 does not prove that the goal was achieved: the route could have been cancelled.

### Limited wait for stop

```vb
# Limited wait for stop
#
# Reads if there is an automatic route or character steps that have not yet been completed.
#
# Integer 1 - Pathfinder is active or steps remain in the character animation queue; 0 - both
# are missing or the character is not loaded. This is not the number of steps, not the result of achieving the previous
# targets and not a sign of mouse holding.

SUB Main()
    # 100 waits for 50 ms set the approximate limit of 5 seconds.
    # Performing this check does not itself start or stop movement.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**Parameter and execution notes:**

- 100 waits for 50 ms set the approximate limit of 5 seconds.
- Performing this check does not itself start or stop movement.

### Stop active route

```vb
# Stop active route
#
# Reads if there is an automatic route or character steps that have not yet been completed.
#
# Integer 1 - Pathfinder is active or steps remain in the character animation queue; 0 - both
# are missing or the character is not loaded. This is not the number of steps, not the result of achieving the previous
# targets and not a sign of mouse holding.

SUB Main()
    # Move() checks activity, MoverStop() removes the route.
    # Already sent packets can still be confirmed by the server.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**Parameter and execution notes:**

- Move() checks activity, MoverStop() removes the route.
- Already sent packets can still be confirmed by the server.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
