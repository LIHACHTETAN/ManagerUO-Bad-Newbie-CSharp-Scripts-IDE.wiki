# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the server help menu.

## Exact syntax

```text
UO.HelpRequest() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteClientApiCompatibility calls HelpRequest, which transmits GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the server help menu.

ExecuteClientApiCompatibility calls HelpRequest, which transmits GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility calls HelpRequest, which transmits GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `HelpRequest`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the server help menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the server help menu.

    # Requests the server help menu.
    UO.HelpRequest()
End Sub
```

**Parameter and execution notes:**

- Requests the server help menu.

### Explicit option

```vb
# Explicit option
#
# Requests the server help menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteClientApiCompatibility calls HelpRequest, which transmits via Invoke
    # GameActions.RequestHelp. The contents of the menu are determined by the server.

    # ExecuteClientApiCompatibility calls HelpRequest, which transmits GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility calls HelpRequest, which transmits GameActions.RequestHelp via Invoke. The contents of the menu are determined by the server.

### Complete helper function

```vb
# Complete helper function
#
# Requests the server help menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
