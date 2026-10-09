# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the removal of a group member by serial.

## Exact syntax

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and server; the list of participants is not changed synchronously by this command.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the removal of a group member by serial.

PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and server; the list of participants is not changed synchronously by this command.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and server; the list of participants is not changed synchronously by this command.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyRemove`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the removal of a group member by serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests the removal of a group member by serial.

    # Requests the removal of a group member by serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Requests the removal of a group member by serial.

### Explicit option

```vb
# Explicit option
#
# Requests the removal of a group member by serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and
    # servers; the list of participants is not changed synchronously by this command.

    # PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and server; the list of participants is not changed synchronously by this command.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- PartyRemove calls RequestPartyRemoveMember. Resolution depends on the role of the current character and server; the list of participants is not changed synchronously by this command.

### Complete helper function

```vb
# Complete helper function
#
# Requests the removal of a group member by serial.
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
