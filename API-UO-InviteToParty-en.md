# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests an invitation for a character to join the group.

## Exact syntax

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyInvite puts serial through _manager.QueueTarget, then calls RequestPartyInviteByTarget. First, the target's queue is prepared, then the invitation request is sent.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests an invitation for a character to join the group.

PartyInvite puts serial through _manager.QueueTarget, then calls RequestPartyInviteByTarget. First, the target's queue is prepared, then the invitation request is sent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite puts serial through _manager.QueueTarget, then calls RequestPartyInviteByTarget. First, the target's queue is prepared, then the invitation request is sent.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyInvite`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests an invitation for a character to join the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests an invitation for a character to join the group.

    # Requests an invitation for a character to join the group.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Requests an invitation for a character to join the group.

### Explicit option

```vb
# Explicit option
#
# Requests an invitation for a character to join the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyInvite puts serial through _manager.QueueTarget, then calls
    # RequestPartyInviteByTarget. First the target's queue is prepared, then the request is sent
    # invitations.

    # PartyInvite puts serial through _manager.QueueTarget, then calls RequestPartyInviteByTarget. First, the target's queue is prepared, then the invitation request is sent.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- PartyInvite puts serial through _manager.QueueTarget, then calls RequestPartyInviteByTarget. First, the target's queue is prepared, then the invitation request is sent.

### Complete helper function

```vb
# Complete helper function
#
# Requests an invitation for a character to join the group.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists only checks for local object loading
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
