# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables or disables automatic reconnection.

## Exact syntax

```text
UO.SetARStatus(Value:Any) -> Unit
```

## Parameters

- `Value` — 0 turns off; any non-zero integer includes.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.
- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Enables or disables automatic reconnection.

Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetAutoReconnect`.

Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.


## Examples

### Direct call

```vb
# Direct call
#
# Enables or disables automatic reconnection.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Enables or disables automatic reconnection.

    # Enables or disables automatic reconnection.
    UO.SetARStatus(1)
End Sub
```

**Parameter and execution notes:**

- Enables or disables automatic reconnection.

### Explicit option

```vb
# Explicit option
#
# Enables or disables automatic reconnection.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.SetAutoReconnect changes the automatic reconnection setting. The meaning is interpreted
    # as enabled != 0; There is no immediate login/logout to the server.

    # Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.
    UO.SetARStatus(0)
End Sub
```

**Parameter and execution notes:**

- Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.

### Complete helper function

```vb
# Complete helper function
#
# Enables or disables automatic reconnection.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes the client setting. The value is not the result of a connection test and is not
    # confirms processing by the server.

    # Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode is passed as a separate argument
    UO.SetARStatus(mode)
End Sub
```

**Parameter and execution notes:**

- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
