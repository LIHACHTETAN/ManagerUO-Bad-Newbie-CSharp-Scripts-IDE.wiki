# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stops the automatic route Pathfinder.

## Exact syntax

```text
UO.MoverStop() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- Removes local automatic movement. Already sent steps and server confirmations are not recalled.
- This is not TerminateAll: execution of the remaining lines of the script and other procedures continues.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Stops the automatic route Pathfinder.

Registered forms:
```text
UO.MoverStop() -> Unit
```

Removes local automatic movement. Already sent steps and server confirmations are not recalled.

Tested fragment C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StopMoving

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

This is not TerminateAll: execution of the remaining lines of the script and other procedures continues.

Tested fragment C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StopMoving`.

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Remove route

```vb
# Remove route
#
# Stops the automatic route Pathfinder.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # There are no arguments.
    # The command does not return a success code.

    UO.MoverStop()
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- The command does not return a success code.

### Stop only when route is active

```vb
# Stop only when route is active
#
# Stops the automatic route Pathfinder.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # Move() reads automatic movement.
    # Print — local script message; it is not a server confirmation.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**Parameter and execution notes:**

- Move() reads automatic movement.
- Print — local script message; it is not a server confirmation.

### Stop moving and check position

```vb
# Stop moving and check position
#
# Stops the automatic route Pathfinder.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # WAIT=100 ms allows the client to process the next events.
    # After stopping, the coordinates are read separately; delay does not guarantee receipt of all network
    # confirmations.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**Parameter and execution notes:**

- WAIT=100 ms allows the client to process the next events.
- After stopping, the coordinates are read separately; the delay does not guarantee receipt of all network acknowledgments.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
