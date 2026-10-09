# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the server task menu.

## Exact syntax

```text
UO.QuestRequest() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team does not read or create tasks.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the server task menu.

QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team does not read or create tasks.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team does not read or create tasks.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `QuestRequest`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the server task menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the server task menu.

    # Requests the server task menu.
    UO.QuestRequest()
End Sub
```

**Parameter and execution notes:**

- Requests the server task menu.

### Explicit option

```vb
# Explicit option
#
# Requests the server task menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team doesn't read
    # and does not create tasks.

    # QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team does not read or create tasks.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Parameter and execution notes:**

- QuestRequest transmits GameActions.RequestQuestMenu(_world) to the game stream. The team does not read or create tasks.

### Complete helper function

```vb
# Complete helper function
#
# Requests the server task menu.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
