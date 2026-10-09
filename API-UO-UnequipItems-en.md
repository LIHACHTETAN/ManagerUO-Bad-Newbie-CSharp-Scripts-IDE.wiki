# UO.UnequipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Moves the listed items worn by your character into your backpack. An ID belonging to someone else cannot remove your item from the same slot.

## Exact syntax

```text
UO.UnequipItems(Items:Any) -> Any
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

#### 2. UnequipExpected

Runtime parses IDs and calls the bridge. Item, slot and owner validation plus sending occur on the game thread. EquipItem reads ItemData.Layer; GetLayer still reports the current layer. UnequipExpected checks the exact self serial and real backpack. Failed PickUp must not drop an unrelated held item.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnequipExpected`.

#### 3. PickUp

In this chain PickUp receives the full item amount, checks the drag hand, character state and item availability, then sends the pickup request. Its general mouse path may also open a stack-split dialog.

C# bool: true means local pickup acceptance (the general mouse path may instead open a split dialog), false means rejection; neither confirms the server response.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `PickUp`.

#### 4. DropItem

DropItem checks the held serial and destination, sends the move request and sets ItemHold.Dropped. TryMoveItemRequest checks the outcome; UnequipExpected uses it for its 1/0 response.

C# void: no return value.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `DropItem`.




## Examples

### UnequipItems — One selected item or slot

```vb
# UnequipItems — One selected item or slot
#
# Moves the listed items worn by your character into your backpack. An ID belonging to someone
# else cannot remove your item from the same slot.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.

SUB Main()
    # First select a suitable item in game: lasttarget identifies it. Equip/WearItem slot 1 requires
    # a right-hand weapon. Unequip(1) removes the right hand; Disarm/Undress use fixed slot sets. No
    # automatic retry after rejection.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.UnequipItems(item)
END SUB
```

**Parameter and execution notes:**

- First select a suitable item in game: lasttarget identifies it. Equip/WearItem slot 1 requires a right-hand weapon. Unequip(1) removes the right hand; Disarm/Undress use fixed slot sets. No automatic retry after rejection.

### UnequipItems — Two items and saved IDs

```vb
# UnequipItems — Two items and saved IDs
#
# Moves the listed items worn by your character into your backpack. An ID belonging to someone
# else cannot remove your item from the same slot.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.

SUB Main()
    # For equipping, 0x0F5E is an example sword and 0x1B76 an example shield. FindType searches
    # loaded backpack items; ASC converts its hexadecimal ID. Removal reads your current slots. A
    # missing required item ends the scenario. The array holds two IDs, each moved whole.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.UnequipItems(items)
END SUB
```

**Parameter and execution notes:**

- For equipping, 0x0F5E is an example sword and 0x1B76 an example shield. FindType searches loaded backpack items; ASC converts its hexadecimal ID. Removal reads your current slots. A missing required item ends the scenario. The array holds two IDs, each moved whole.

### UnequipItems — Complete helper with bounded confirmation

```vb
# UnequipItems — Complete helper with bounded confirmation
#
# Moves the listed items worn by your character into your backpack. An ID belonging to someone
# else cannot remove your item from the same slot.
#
# Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server
# confirmation, an ID or a count. The server can reject later; inspect actual equipment after
# its reply.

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
    IF UO.ObjAtLayerEx(layer, UO.Self()) <> item THEN
        RETURN 0
    END IF
    IF NOT UO.UnequipItems(item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = 0 THEN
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

[ru](API-UO-UnequipItems) · [en](API-UO-UnequipItems-en) · [uk](API-UO-UnequipItems-uk) · [de](API-UO-UnequipItems-de) · [fr](API-UO-UnequipItems-fr) · [it](API-UO-UnequipItems-it) · [es](API-UO-UnequipItems-es) · [zh-tw](API-UO-UnequipItems-zh-tw) · [ja](API-UO-UnequipItems-ja) · [ko](API-UO-UnequipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
