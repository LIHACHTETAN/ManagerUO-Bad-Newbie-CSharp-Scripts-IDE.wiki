# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resets an item previously successfully taken by Drag/DragItem in the same runtime.

## Exact syntax

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Parameters

- `MoveIntoID` — destination Serial, backpack or set name AddObject. The number 0 means earth. Use backpack rather than self: This low-level argument resolves self into a serial character.
- `X` — For a container - a place inside the gump (-1/65535 automatically); for the earth - world X.
- `Y` — For a container - a place inside the gump (-1/65535 automatically); for the earth - world Y.
- `Z` — Drop height; in the container usually 0, on the ground the actual point is Z.

## Returns

Integer 1 - reset has been sent and the cursor is marked Dropped; 0 - There was no successful DragItem, the cursor has changed/is unavailable, or the assignment is invalid. The Any compatibility metadata does not change this result. This is not a quantity or serial.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- All four arguments are required. This option does not retake the item; Drop and MoveItem perform a complete transfer over serial.
- It is checked that it is the object memorized by this runtime that is being held. An item taken by someone else or taken by hand should not be dropped accidentally.
- After sending, the capture memory is cleared. Setting GrabDelay adds a pause to the script flow. Server failure is possible after return.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Resets an item previously successfully taken by Drag/DragItem in the same runtime. At this stage `DropDraggedItem` are called. All four arguments are required. This option does not retake the item; Drop and MoveItem perform a complete transfer over serial. It is checked that it is the object memorized by this runtime that is being held. An item taken by someone else or taken by hand should not be dropped accidentally. After sending, the capture memory is cleared. Installed GrabDelay adds a pause in the script flow. Server failure is possible after return.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

The `DropDraggedItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called. The status of `GrabDelay` is read or changed.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DropDraggedItem`.

Result of the external command: Integer 1 - reset is sent and the cursor is marked Dropped; 0 - There was no successful DragItem, the cursor has changed/is unavailable, or the assignment is invalid. The Any compatibility metadata does not change this result. This is not a quantity or serial.


## Examples

### Automatic place in the backpack

```vb
# Automatic place in the backpack
#
# Resets an item previously successfully taken by Drag/DragItem in the same runtime.
#
# Integer 1 - reset has been sent and the cursor is marked Dropped; 0 - There was no successful
# DragItem, the cursor has changed/is unavailable, or the assignment is invalid. The Any
# compatibility metadata does not change this result. This is not a quantity or serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # Successful capture is verified before release.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Successful capture is verified before release.

### Space inside the chest

```vb
# Space inside the chest
#
# Resets an item previously successfully taken by Drag/DragItem in the same runtime.
#
# Integer 1 - reset has been sent and the cursor is marked Dropped; 0 - There was no successful
# DragItem, the cursor has changed/is unavailable, or the assignment is invalid. The Any
# compatibility metadata does not change this result. This is not a quantity or serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # chest is specified via AddObject. X=60/Y=70 - coordinates in his gump.
    # amount=10 refers to Drag, DropItem does not have its own quantity.

    # chest is specified via AddObject. X=60/Y=70 - coordinates in his gump.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- chest is specified via AddObject. X=60/Y=70 - coordinates in his gump.
- amount=10 refers to Drag, DropItem does not have its own quantity.

### Place on the ground under the character

```vb
# Place on the ground under the character
#
# Resets an item previously successfully taken by Drag/DragItem in the same runtime.
#
# Integer 1 - reset has been sent and the cursor is marked Dropped; 0 - There was no successful
# DragItem, the cursor has changed/is unavailable, or the assignment is invalid. The Any
# compatibility metadata does not change this result. This is not a quantity or serial.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # MoveIntoID=0 clearly chooses land.
    # X/Y/Z is a world point, not container coordinates.

    # MoveIntoID=0 clearly chooses land.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Parameter and execution notes:**

- MoveIntoID=0 clearly chooses land.
- X/Y/Z is a world point, not container coordinates.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
