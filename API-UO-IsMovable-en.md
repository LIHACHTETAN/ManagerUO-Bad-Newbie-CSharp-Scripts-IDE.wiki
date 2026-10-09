# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks local signs of portability of a known item according to the selection rules Classic UO.

## Exact syntax

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## Parameters

- `ObjID` — Mandatory serial/ID of a specific object: Integer, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not graphic/type. Unspecified name resolves to 0; the command does not open any new target.

## Returns

Integer 1 - The item has not been removed, is not multi, and is not blocked by the local weight/Movable rule for items on the ground. Integer 0 - mobile, multi, unknown/removed item or blocked item on the ground. 1 does not guarantee successful Drag/MoveItem: range, access, cursor state and final server decision are checked separately.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.
- On the ground, an item is considered locked when its record weight tiledata is greater than 90 and the server flag Movable is missing. Weight 90 and smaller does not require this flag.
- Inside a container, the rule of blocking an item on the ground does not apply. The weight of tiledata is a service attribute here, and not GetQuantity and not the current weight of the character.
- Other customer documentation may have different weight descriptions. This client's actual rule GameActions.PickUp is described here.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Checks local signs of portability of a known item according to the selection rules Classic UO.

Registered forms:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

The local client model is read; There are no requests to the server, no waiting or moving.

Tested fragment C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. IsMovable

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The result refers to the moment of reading. After WAIT or another action, the object and its flags may change.

Tested fragment C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsMovable`.

Integer 1 - The item has not been removed, is not multi, and is not blocked by the local weight/Movable rule for items on the ground. Integer 0 - mobile, multi, unknown/removed item or blocked item on the ground. 1 does not guarantee successful Drag/MoveItem: range, access, cursor state and final server decision are checked separately.


## Examples

### Check the last item without moving it

```vb
# Check the last item without moving it
#
# Checks local signs of portability of a known item according to the selection rules Classic UO.
#
# Integer 1 - the item is not deleted, not multi and not blocked by the local weight rule/Movable for
# objects on the ground. Integer 0 - mobile, multi, unknown/removed item or
# blocked object on the ground. 1 does not guarantee successful Drag/MoveItem: range, access,
# the cursor state and the server's final decision are checked separately.

SUB Main()
    # item - serial of the last item used. The number movable is not its quantity.
    # The example does not pick up anything and does not send anything to the server.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**Parameter and execution notes:**

- item - serial of the last item used. The number movable is not its quantity.
- The example does not pick up anything and does not send anything to the server.

### Separately estimate the sign and distance

```vb
# Separately estimate the sign and distance
#
# Checks local signs of portability of a known item according to the selection rules Classic UO.
#
# Integer 1 - the item is not deleted, not multi and not blocked by the local weight rule/Movable for
# objects on the ground. Integer 0 - mobile, multi, unknown/removed item or
# blocked object on the ground. 1 does not guarantee successful Drag/MoveItem: range, access,
# the cursor state and the server's final decision are checked separately.

SUB Main()
    # For an item on the ground, GetDistance shows the client's known range.
    # Even with movable=1 the object may be too far away. A positive result is not
    # server permission to transfer.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**Parameter and execution notes:**

- For an item on the ground, GetDistance shows the client's known range.
- Even with movable=1 the object may be too far away. A positive result does not indicate permission from the server to transfer.

### Check the entire found stack

```vb
# Check the entire found stack
#
# Checks local signs of portability of a known item according to the selection rules Classic UO.
#
# Integer 1 - the item is not deleted, not multi and not blocked by the local weight rule/Movable for
# objects on the ground. Integer 0 - mobile, multi, unknown/removed item or
# blocked object on the ground. 1 does not guarantee successful Drag/MoveItem: range, access,
# the cursor state and the server's final decision are checked separately.

SUB Main()
    # FindType selects one serial gold of any color in the backpack.
    # IsMovable checks the entire item. GetQuantity separately reads the number of ones; result
    # IsMovable does not replace this counter.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType selects one serial gold of any color in the backpack.
- IsMovable checks the entire item. GetQuantity separately reads the number of units; the result IsMovable does not replace this counter.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
