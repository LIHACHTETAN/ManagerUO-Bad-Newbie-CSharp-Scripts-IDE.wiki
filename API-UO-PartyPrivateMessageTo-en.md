# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a private message to a group member.

## Exact syntax

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Parameters

- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `Msg` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message to the transmitted serial. The order is first ObjID, then Msg.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sends a private message to a group member.

PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message to the transmitted serial. The order is first ObjID, then Msg.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message to the transmitted serial. The order is first ObjID, then Msg.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartySay`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Sends a private message to a group member.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sends a private message to a group member.

    # Sends a private message to a group member.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Parameter and execution notes:**

- Sends a private message to a group member.

### Explicit option

```vb
# Explicit option
#
# Sends a private message to a group member.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message
    # transmitted by serial. The order is first ObjID, then Msg.

    # PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message to the transmitted serial. The order is first ObjID, then Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Parameter and execution notes:**

- PartySay receives Text(1) and Arg(0); GameActions.SayParty(text, serial) addresses the message to the transmitted serial. The order is first ObjID, then Msg.

### Complete helper function

```vb
# Complete helper function
#
# Sends a private message to a group member.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID must refer to the correct group member
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
