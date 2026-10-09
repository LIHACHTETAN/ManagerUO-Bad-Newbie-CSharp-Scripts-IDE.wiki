# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for an item at graphic/hue and places it in the next target's queue.

## Exact syntax

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Parameters

- `type` — Graphic/type Integer, hex-string or installed named type. This is not a serial item.
- `color` — Optional Integer hue; by default -1 is any color.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Region: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly update runtime TicksTarget.
- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitTargetGround

Searches for an item at graphic/hue and places it in the next target's queue.

Region: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly update runtime TicksTarget.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetGround`.

#### 2. FindType

Region: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly update runtime TicksTarget.

No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindType`.

#### 3. WaitTargetObject

No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.


## Examples

### Direct call

```vb
# Direct call
#
# Searches for an item at graphic/hue and places it in the next target's queue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Searches for an item at graphic/hue and places it in the next target's queue.

    # Searches for an item at graphic/hue and places it in the next target's queue.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Parameter and execution notes:**

- Searches for an item at graphic/hue and places it in the next target's queue.

### Explicit option

```vb
# Explicit option
#
# Searches for an item at graphic/hue and places it in the next target's queue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Region: ground/container selector 1 without recursive search. Bridge.FindType returns
    # found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly
    # update runtime TicksTarget.

    # Region: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly update runtime TicksTarget.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Parameter and execution notes:**

- Region: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; when serial>0 is called bridge.WaitTargetObject. These methods do not directly update runtime TicksTarget.

### Complete helper function

```vb
# Complete helper function
#
# Searches for an item at graphic/hue and places it in the next target's queue.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems;
    # the team does not use the found item and does not wait for cursor.

    # No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Parameter and execution notes:**

- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; the team does not use the found item and does not wait for cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
