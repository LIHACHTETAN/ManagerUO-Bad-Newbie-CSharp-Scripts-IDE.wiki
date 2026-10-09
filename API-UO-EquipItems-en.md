# UO.EquipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Equips one item or an array of items. Each slot comes from wearable tile data, so items in a backpack can be equipped.

## Exact syntax

```text
UO.EquipItems(Items:Any) -> Any
```

## Parameters

- `Items` — Required item ID or array of IDs. Array entries are integers or numeric hexadecimal strings. A scalar also accepts "lasttarget"/an AddObject name. DIM items[1] creates two entries, indexed 0 and 1. These are items, not slots or types.

## Returns

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Items must be loaded and the drag hand free. Removal requires the real self backpack, without a GrabBag fallback. Missing, destroyed or unsuitable items fail. UnequipItems cannot remove someone else’s items. A batch is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after an accepted request before the next entry; Disarm/Undress after each occupied slot. Accepted removal also observes DropDelay. Other runtimes are unchanged; lower delays do not bypass server restrictions.
- Wrong arity, an unknown slot name or a value that cannot be converted can raise a script error instead of 0. Equipment snapshots contain only loaded data. ChangeAndConfirm uses layer=1 for the right hand; pass the actual slot for another item.
- For an array, 1 means every listed operation was accepted; any rejection produces 0. Remaining entries are still processed, without rollback. An empty array returns 1 with no action. Disarm/Undress also return 1 when all relevant slots are already empty; partial failure returns 0.
- [UO.EquipItems](API-UO-EquipItems-en) · [UO.UnequipItems](API-UO-UnequipItems-en) · [UO.DressSpeed](API-UO-DressSpeed-en) · [UO.DropDelay](API-UO-DropDelay-en) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-en)

### Internal functions: from call to result

Runtime parses IDs and calls the bridge. Item, slot and owner validation plus sending occur on the game thread. EquipItem reads ItemData.Layer; GetLayer still reports the current layer. UnequipExpected checks the exact self serial and real backpack. Failed PickUp must not drop an unrelated held item.

#### 1. ChangeEquipmentItems

For an array, 1 means every listed operation was accepted; any rejection produces 0. Remaining entries are still processed, without rollback. An empty array returns 1 with no action. Disarm/Undress also return 1 when all relevant slots are already empty; partial failure returns 0.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ChangeEquipmentItems`.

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

### EquipItems — One selected item or slot

```vb
# EquipItems — One selected item or slot
#
# Equips one item or an array of items. Each slot comes from wearable tile data, so items in a
# backpack can be equipped.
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
    RETURN UO.EquipItems(item)
END SUB
```

**Parameter and execution notes:**

- First select a suitable item in game: lasttarget identifies it. Equip/WearItem slot 1 requires a right-hand weapon. Unequip(1) removes the right hand; Disarm/Undress use fixed slot sets. No automatic retry after rejection.

### EquipItems — Two items and saved IDs

```vb
# EquipItems — Two items and saved IDs
#
# Equips one item or an array of items. Each slot comes from wearable tile data, so items in a
# backpack can be equipped.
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
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.EquipItems(items)
END SUB
```

**Parameter and execution notes:**

- For equipping, 0x0F5E is an example sword and 0x1B76 an example shield. FindType searches loaded backpack items; ASC converts its hexadecimal ID. Removal reads your current slots. A missing required item ends the scenario. The array holds two IDs, each moved whole.

### EquipItems — Complete helper with bounded confirmation

```vb
# EquipItems — Complete helper with bounded confirmation
#
# Equips one item or an array of items. Each slot comes from wearable tile data, so items in a
# backpack can be equipped.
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
    IF NOT UO.EquipItems(item) THEN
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

[ru](API-UO-EquipItems) · [en](API-UO-EquipItems-en) · [uk](API-UO-EquipItems-uk) · [de](API-UO-EquipItems-de) · [fr](API-UO-EquipItems-fr) · [it](API-UO-EquipItems-it) · [es](API-UO-EquipItems-es) · [zh-tw](API-UO-EquipItems-zh-tw) · [ja](API-UO-EquipItems-ja) · [ko](API-UO-EquipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
