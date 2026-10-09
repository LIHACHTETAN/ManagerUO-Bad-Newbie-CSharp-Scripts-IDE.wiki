# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests a greeting animation.

## Exact syntax

```text
UO.Salute() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Salute calls GameActions.EmoteAction("salute") via Invoke. This is the character's action, not the text of UO.Say.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests a greeting animation.

Salute calls GameActions.EmoteAction("salute") via Invoke. This is the character's action, not the text of UO.Say.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute calls GameActions.EmoteAction("salute") via Invoke. This is the character's action, not the text of UO.Say.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Salute`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests a greeting animation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests a greeting animation.

    # Requests a greeting animation.
    UO.Salute()
End Sub
```

**Parameter and execution notes:**

- Requests a greeting animation.

### Explicit option

```vb
# Explicit option
#
# Requests a greeting animation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Salute calls GameActions.EmoteAction("salute") via Invoke. This is a character action, not
    # text UO.Say.

    # Salute calls GameActions.EmoteAction("salute") via Invoke. This is the character's action, not the text of UO.Say.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**Parameter and execution notes:**

- Salute calls GameActions.EmoteAction("salute") via Invoke. This is the character's action, not the text of UO.Say.

### Complete helper function

```vb
# Complete helper function
#
# Requests a greeting animation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
