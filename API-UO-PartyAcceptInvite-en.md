# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Accepts the saved invitation to the group.

## Exact syntax

```text
UO.PartyAcceptInvite() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Accepts the saved invitation to the group.

PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyAcceptInvite`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Accepts the saved invitation to the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Accepts the saved invitation to the group.

    # Accepts the saved invitation to the group.
    UO.PartyAcceptInvite()
End Sub
```

**Parameter and execution notes:**

- Accepts the saved invitation to the group.

### Explicit option

```vb
# Explicit option
#
# Accepts the saved invitation to the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyAcceptInvite if Party.Inviter is non-zero sends RequestPartyAccept, locally
    # assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.

    # PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Parameter and execution notes:**

- PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.

### Complete helper function

```vb
# Complete helper function
#
# Accepts the saved invitation to the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
