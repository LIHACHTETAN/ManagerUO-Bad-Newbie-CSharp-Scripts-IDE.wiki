# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the door to be opened for the character.

## Exact syntax

```text
UO.OpenDoor() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and opening rules belong to GameActions/server.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the door to be opened for the character.

OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and opening rules belong to GameActions/server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and opening rules belong to GameActions/server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `OpenDoor`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the door to be opened for the character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the door to be opened for the character.

    # Requests the door to be opened for the character.
    UO.OpenDoor()
End Sub
```

**Parameter and execution notes:**

- Requests the door to be opened for the character.

### Explicit option

```vb
# Explicit option
#
# Requests the door to be opened for the character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and
    # opening rules belong to GameActions/server.

    # OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and opening rules belong to GameActions/server.
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**Parameter and execution notes:**

- OpenDoor calls GameActions.OpenDoor via Invoke. Serial doors are not accepted; search and opening rules belong to GameActions/server.

### Complete helper function

```vb
# Complete helper function
#
# Requests the door to be opened for the character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
