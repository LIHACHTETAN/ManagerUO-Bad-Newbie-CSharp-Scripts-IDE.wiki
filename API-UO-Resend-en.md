# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a request to resync the world.

## Exact syntax

```text
UO.Resend() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not a reconnection, or an acknowledgment that data has been received.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sends a request to resync the world.

Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not a reconnection, or an acknowledgment that data has been received.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not a reconnection, or an acknowledgment that data has been received.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Resync`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Sends a request to resync the world.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends a request to resync the world.

    # Sends a request to resync the world.
    UO.Resend()
End Sub
```

**Parameter and execution notes:**

- Sends a request to resync the world.

### Explicit option

```vb
# Explicit option
#
# Sends a request to resync the world.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not
    # reconnection and failure to confirm receipt of data.

    # Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not a reconnection, or an acknowledgment that data has been received.
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**Parameter and execution notes:**

- Resync sends NetClient.Socket.Send_Resync on the game stream. This is an update request, not a reconnection, or an acknowledgment that data has been received.

### Complete helper function

```vb
# Complete helper function
#
# Sends a request to resync the world.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
