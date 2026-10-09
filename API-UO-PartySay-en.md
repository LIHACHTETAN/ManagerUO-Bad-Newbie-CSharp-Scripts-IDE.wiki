# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a message to the entire group.

## Exact syntax

```text
UO.PartySay(Msg:Any) -> Unit
```

## Parameters

- `Msg` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Calls GameActions.SayParty(text, 0). Zero serial means group message; group composition and delivery are determined by the server.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sends a message to the entire group.

Calls GameActions.SayParty(text, 0). Zero serial means group message; group composition and delivery are determined by the server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartySay

Calls GameActions.SayParty(text, 0). Zero serial means group message; group composition and delivery are determined by the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartySay`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Sends a message to the entire group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends a message to the entire group.

    # Sends a message to the entire group.
    UO.PartySay("Ready")
End Sub
```

**Parameter and execution notes:**

- Sends a message to the entire group.

### Explicit option

```vb
# Explicit option
#
# Sends a message to the entire group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Calls GameActions.SayParty(text, 0). Zero serial means group message; composition
    # groups and delivery are determined by the server.

    # Calls GameActions.SayParty(text, 0). Zero serial means group message; group composition and delivery are determined by the server.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Calls GameActions.SayParty(text, 0). Zero serial means group message; group composition and delivery are determined by the server.

### Complete helper function

```vb
# Complete helper function
#
# Sends a message to the entire group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    SendText("Ready")
End Sub

Sub SendText(message)
    # The example skips the empty line here, not API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
