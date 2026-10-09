# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Declines a saved group invitation.

## Exact syntax

```text
UO.PartyDeclineInvite() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter. Without an invitation there is no action.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Declines a saved group invitation.

PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter. Without an invitation there is no action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter. Without an invitation there is no action.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyDeclineInvite`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Declines a saved group invitation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Declines a saved group invitation.

    # Declines a saved group invitation.
    UO.PartyDeclineInvite()
End Sub
```

**Parameter and execution notes:**

- Declines a saved group invitation.

### Explicit option

```vb
# Explicit option
#
# Declines a saved group invitation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter.
    # Without an invitation there is no action.

    # PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter. Without an invitation there is no action.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Parameter and execution notes:**

- PartyDeclineInvite if Party.Inviter is non-zero, sends Send_PartyDecline and clears Inviter. Without an invitation there is no action.

### Complete helper function

```vb
# Complete helper function
#
# Declines a saved group invitation.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
