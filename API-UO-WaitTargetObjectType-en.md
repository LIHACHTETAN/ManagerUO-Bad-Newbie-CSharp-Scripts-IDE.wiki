# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares two sequential targets: a given object and a found object on the ground.

## Exact syntax

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `type` — Graphic/type of the second item, Integer/hex/named type.
- `color` — Optional hue second subject; -1 is any by default.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.
- If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitTargetObjectType

Prepares two sequential targets: a given object and a found object on the ground.

Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObjectType`.

#### 2. FindType

Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.

If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindType`.

#### 3. WaitTargetObject

If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetObject`.

If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.


## Examples

### Direct call

```vb
# Direct call
#
# Prepares two sequential targets: a given object and a found object on the ground.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prepares two sequential targets: a given object and a found object on the ground.

    # Prepares two sequential targets: a given object and a found object on the ground.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Parameter and execution notes:**

- Prepares two sequential targets: a given object and a found object on the ground.

### Explicit option

```vb
# Explicit option
#
# Prepares two sequential targets: a given object and a found object on the ground.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both
    # positive, causes bridge.WaitTargetObject(first,second). The order of the targets is maintained.

    # Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Parameter and execution notes:**

- Allows the first serial through GetObject; the second looks for FindType(type,color,1,-1,false). If both are positive, calls bridge.WaitTargetObject(first,second). The order of the targets is maintained.

### Complete helper function

```vb
# Complete helper function
#
# Prepares two sequential targets: a given object and a found object on the ground.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # If at least one target is missing/non-positive - message and CancelNextTarget, both targets are not
    # are placed. The branch does not update TicksTarget and does not use the item.

    # If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Parameter and execution notes:**

- If at least one goal is missing/non-positive - message and CancelNextTarget, both goals are not set. The branch does not update TicksTarget and does not use the item.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
