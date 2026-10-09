# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Picks up a specific item and remembers it for DropItem this runtime.

## Exact syntax

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Parameters

- `ObjID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `Count` — The number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove.

## Returns

Integer 1 — the client accepted the rise; 0 - item not found or PickUp failed. The Any compatibility metadata does not mean an arbitrary result type. This is not serial.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Both arguments are required. There is no built-in wait for confirmation; the form Drag(id,amount,timeout) adds the expectation of a local Picking.
- After a successful capture, complete action DropItem. An item manually picked up by the mouse does not set the DragItem memory of the given runtime.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Picks up a specific item and remembers it for DropItem this runtime. At this stage `DragItem` are called. Both arguments are required. There is no built-in waiting for confirmation; the form Drag(id,amount,timeout) adds the expectation of a local Picking. After a successful capture, complete action DropItem. An item manually picked up by the mouse does not set the DragItem memory of the given runtime.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. DragItem

The `DragItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DragItem`.

Result of the external command: Integer 1 - the client accepted the rise; 0 - item not found or PickUp failed. The Any compatibility metadata does not mean an arbitrary result type. This is not serial.


## Examples

### Raise the entire stack

```vb
# Raise the entire stack
#
# Picks up a specific item and remembers it for DropItem this runtime.
#
# Integer 1 — the client accepted the rise; 0 - item not found or PickUp failed. The Any
# compatibility metadata does not mean an arbitrary result type. This is not serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # ObjID=loot through AddObject, Count=0 - the entire stack.
    # The second team drops the same picked up item.

    # ObjID=loot through AddObject, Count=0 - the entire stack.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID=loot through AddObject, Count=0 - the entire stack.
- The second team drops the same picked up item.

### Raise five units

```vb
# Raise five units
#
# Picks up a specific item and remembers it for DropItem this runtime.
#
# Integer 1 — the client accepted the rise; 0 - item not found or PickUp failed. The Any
# compatibility metadata does not mean an arbitrary result type. This is not serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # Replace ObjID with your serial. Count=5 refers to units of the same stack.
    # The 44/55 location is inside the backpack gump.

    # Replace ObjID with your serial. Count=5 refers to units of the same stack.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- Replace ObjID with your serial. Count=5 refers to units of the same stack.
- The 44/55 location is inside the backpack gump.

### Show failed capture

```vb
# Show failed capture
#
# Picks up a specific item and remembers it for DropItem this runtime.
#
# Integer 1 — the client accepted the rise; 0 - item not found or PickUp failed. The Any
# compatibility metadata does not mean an arbitrary result type. This is not serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # picked — Integer 1/0.
    # Do not call DropItem after a failed capture: the cursor may belong to another activity.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- picked — Integer 1/0.
- Do not call DropItem after a failed capture: the cursor may belong to another activity.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
