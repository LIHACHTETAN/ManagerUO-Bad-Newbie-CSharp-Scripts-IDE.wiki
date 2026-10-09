# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Cancels/sets the expected target or sends an explicit target packet.

## Exact syntax

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameters

- `object` — One argument: serial/alias is set via WaitTargetObject. Without arguments - CancelTarget.
- `targetKey` — In the forms 2/7 the arguments Integer ID target request, usually UO.TargetID(). It is sent directly to the packet, it is not keypress.
- `target` — Form 2: serial/alias or "lasttile". Form 7: serial object; "ground" leaves serial=0.
- `targetType` — Form 7 only: protocol type target, usually 0 object, 1 tile. Reduced to byte.
- `type` — Form 7 only: graphic and world coordinates for tile/unknown object; graphic/X/Y are reduced to ushort, Z to sbyte. For the known entity, bridge replaces them with the actual fields entity.
- `x` — Form 7 only: graphic and world coordinates for tile/unknown object; graphic/X/Y are reduced to ushort, Z to sbyte. For the known entity, bridge replaces them with the actual fields entity.
- `y` — Form 7 only: graphic and world coordinates for tile/unknown object; graphic/X/Y are reduced to ushort, Z to sbyte. For the known entity, bridge replaces them with the actual fields entity.
- `z` — Form 7 only: graphic and world coordinates for tile/unknown object; graphic/X/Y are reduced to ushort, Z to sbyte. For the known entity, bridge replaces them with the actual fields entity.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. The 2/7 forms call Target directly and send Send_TargetObject, not the next target's queue.
- In the form 2 "lasttile" takes graphic/X/Y/Z of the saved tile target; its absence displays a message. An unknown object alias also displays a message. Form 7 with targetType=0 tries to resolve serial; other types leave serial=0.
- Bridge.Target does not check active cursor/targetKey match; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.
- Explicit 2/7-argument forms send the packet directly: negative serial becomes 0, targetKey is cast to uint, and this branch does not clear the local target cursor/queue or update TicksTarget. For an active cursor managed by the client, TargetToObject/TargetToTile use a different path.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Cancels/sets the expected target or sends an explicit target packet.

Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. The 2/7 forms call Target directly and send Send_TargetObject, not the next target's queue.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. Target

Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. The 2/7 forms call Target directly and send Send_TargetObject, not the next target's queue.

In the form 2 "lasttile" takes graphic/X/Y/Z of the saved tile target; its absence displays a message. An unknown object alias also displays a message. Form 7 with targetType=0 tries to resolve serial; other types leave serial=0.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Target`.

#### 3. Target

In the form 2 "lasttile" takes graphic/X/Y/Z of the saved tile target; its absence displays a message. An unknown object alias also displays a message. Form 7 with targetType=0 tries to resolve serial; other types leave serial=0.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Target`.

Bridge.Target does not check active cursor/targetKey match; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.


## Examples

### Direct call

```vb
# Direct call
#
# Cancels/sets the expected target or sends an explicit target packet.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Cancels/sets the expected target or sends an explicit target packet.

    # Cancels/sets the expected target or sends an explicit target packet.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Parameter and execution notes:**

- Cancels/sets the expected target or sends an explicit target packet.

### Explicit option

```vb
# Explicit option
#
# Cancels/sets the expected target or sends an explicit target packet.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. Forms 2/7
    # call Target directly and send Send_TargetObject, not the next target's queue.

    # Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. The 2/7 forms call Target directly and send Send_TargetObject, not the next target's queue.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Parameter and execution notes:**

- Forms with no/one arguments go to ExecuteLegacyManualAlias and manage the queue. The 2/7 forms call Target directly and send Send_TargetObject, not the next target's queue.

### Complete helper function

```vb
# Complete helper function
#
# Cancels/sets the expected target or sends an explicit target packet.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.Target does not check active cursor/targetKey match; pass the current ID. Not
    # use the old key from the previous request. The call does not wait to be accepted by the server.

    # Bridge.Target does not check active cursor/targetKey match; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.Target does not check active cursor/targetKey match; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
