# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the boat to stop moving.

## Exact syntax

```text
UO.StopBoat() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the boat to stop moving.

StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StopBoat`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the boat to stop moving.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the boat to stop moving.

    # Requests the boat to stop moving.
    UO.StopBoat()
End Sub
```

**Parameter and execution notes:**

- Requests the boat to stop moving.

### Explicit option

```vb
# Explicit option
#
# Requests the boat to stop moving.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without
    # Player) and speed=0. The request does not return the server position of the boat.

    # StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Parameter and execution notes:**

- StopBoat calls BoatMovingManager.MoveRequest with direction Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.

### Complete helper function

```vb
# Complete helper function
#
# Requests the boat to stop moving.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
