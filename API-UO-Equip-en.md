# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Equips a selected item in the specified slot on your character.

## Exact syntax

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## Parameters

- `layer` — Slot number: for example 1 is the right hand and 2 the left. Equip and Unequip also accept names such as "Rhand"; WearItem uses a numeric slot. It must match the item’s wearable slot, not its graphic or ID.
- `Layer` — Slot number: for example 1 is the right hand and 2 the left. Equip and Unequip also accept names such as "Rhand"; WearItem uses a numeric slot. It must match the item’s wearable slot, not its graphic or ID.
- `id` — ID of a loaded item: integer, hexadecimal string, "lasttarget" or an AddObject name. Not a type. The example first searches for graphic 0x0F5E and uses the resulting item ID.
- `ObjID` — ID of a loaded item: integer, hexadecimal string, "lasttarget" or an AddObject name. Not a type. The example first searches for graphic 0x0F5E and uses the resulting item ID.

## Returns

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Items must be loaded and the drag hand free. Removal requires the real self backpack, without a GrabBag fallback. Missing, destroyed or unsuitable items fail. UnequipItems cannot remove someone else’s items. A batch is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after an accepted request before the next entry; Disarm/Undress after each occupied slot. Accepted removal also observes DropDelay. Other runtimes are unchanged; lower delays do not bypass server restrictions.
- Wrong arity, an unknown slot name or a value that cannot be converted can raise a script error instead of 0. Equipment snapshots contain only loaded data. ChangeAndConfirm uses layer=1 for the right hand; pass the actual slot for another item.
- [UO.EquipItems](API-UO-EquipItems-en) · [UO.UnequipItems](API-UO-UnequipItems-en) · [UO.DressSpeed](API-UO-DressSpeed-en) · [UO.DropDelay](API-UO-DropDelay-en) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-en)

### Internal functions: from call to result

Runtime parses IDs and calls the bridge. Item, slot and owner validation plus sending occur on the game thread. EquipItem reads ItemData.Layer; GetLayer still reports the current layer. UnequipExpected checks the exact self serial and real backpack. Failed PickUp must not drop an unrelated held item.

#### 1. Equip

Equips a selected item in the specified slot on your character.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Equip`.

#### 2. TryEquipItem

Runtime parses IDs and calls the bridge. Item, slot and owner validation plus sending occur on the game thread. EquipItem reads ItemData.Layer; GetLayer still reports the current layer. UnequipExpected checks the exact self serial and real backpack. Failed PickUp must not drop an unrelated held item.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TryEquipItem`.

#### 3. PickUp

In this chain PickUp receives the full item amount, checks the drag hand, character state and item availability, then sends the pickup request. Its general mouse path may also open a stack-split dialog.

C# bool: true means local pickup acceptance (the general mouse path may instead open a split dialog), false means rejection; neither confirms the server response.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `PickUp`.

#### 4. Equip

Equip checks the held wearable item, sends the equip request and sets ItemHold.Dropped. TryEquipItem reads this flag to produce the UO command result.

C# void: no return value.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `Equip`.




## Examples

### Equip — One selected item or slot

```vb
# Equip — One selected item or slot
#
# Equips a selected item in the specified slot on your character.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # First select a suitable item in game: lasttarget identifies it. Equip/WearItem slot 1 requires
    # a right-hand weapon. Unequip(1) removes the right hand; Disarm/Undress use fixed slot sets. No
    # automatic retry after rejection.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**Parameter and execution notes:**

- First select a suitable item in game: lasttarget identifies it. Equip/WearItem slot 1 requires a right-hand weapon. Unequip(1) removes the right hand; Disarm/Undress use fixed slot sets. No automatic retry after rejection.

### Equip — Two items and saved IDs

```vb
# Equip — Two items and saved IDs
#
# Equips a selected item in the specified slot on your character.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # For equipping, 0x0F5E is an example sword and 0x1B76 an example shield. FindType searches
    # loaded backpack items; ASC converts its hexadecimal ID. Removal reads your current slots. A
    # missing required item ends the scenario. The array holds two IDs, each moved whole.

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Parameter and execution notes:**

- For equipping, 0x0F5E is an example sword and 0x1B76 an example shield. FindType searches loaded backpack items; ASC converts its hexadecimal ID. Removal reads your current slots. A missing required item ends the scenario. The array holds two IDs, each moved whole.

### Equip — Complete helper with bounded confirmation

```vb
# Equip — Complete helper with bounded confirmation
#
# Equips a selected item in the specified slot on your character.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # ChangeAndConfirm calls the command once, then checks actual state up to 20 times with 100 ms
    # waits. 1 means the desired state was observed; 0 means rejection or timeout. This is our
    # helper’s result, not a new builtin. The action call itself can also take time.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Parameter and execution notes:**

- ChangeAndConfirm calls the command once, then checks actual state up to 20 times with 100 ms waits. 1 means the desired state was observed; 0 means rejection or timeout. This is our helper’s result, not a new builtin. The action call itself can also take time.

---

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
