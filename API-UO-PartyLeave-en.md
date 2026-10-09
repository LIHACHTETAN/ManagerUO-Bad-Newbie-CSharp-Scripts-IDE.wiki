# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the current character to leave the group.

## Exact syntax

```text
UO.PartyLeave() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the current character to leave the group.

PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyLeave`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the current character to leave the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the current character to leave the group.

    # Requests the current character to leave the group.
    UO.PartyLeave()
End Sub
```

**Parameter and execution notes:**

- Requests the current character to leave the group.

### Explicit option

```vb
# Explicit option
#
# Requests the current character to leave the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player
    # doesn't send anything.

    # PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Parameter and execution notes:**

- PartyLeave in the presence of Player causes GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.

### Complete helper function

```vb
# Complete helper function
#
# Requests the current character to leave the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
