# UO.Arm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Restores a previously saved named weapon and shield set.

## Exact syntax

```text
UO.Arm(name:String) -> Unit
```

## Parameters

- `name` — String set name, such as "travel" or "battle", case insensitive. Clothing and weapon stores are separate, so both may use the same name. Not an item ID or filename. Only SetDress permits omission: it saves the separate default set for DressSavedSet/EquipDressSet.

## Returns

Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes the record, not worn equipment.

## Behavior

- Clothing slots: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapon slots: 1 and 2 only. Hair, beard, backpack, mount and bank are excluded.
- Records serials of loaded items currently worn by self. Saving the same name replaces it. Empty slots matter: restoration removes an item from a slot saved as empty into the actual backpack. A completely empty saved set therefore removes equipment in its supported slots.
- Stored in runtime state. The command does not create a file or guarantee transfer to another profile/new runtime. Save the required set in the state being used. Persisting the overall client state is a separate mechanism.
- An already matching serial is skipped without use/pickup. Missing items are not replaced by similar types. A failure does not undo earlier actions or prevent later attempts; no rollback. Requires a connection and loaded items; removal needs the real backpack.
- UO.Set("equipfordress", 0) selects use-item requests (initial mode); nonzero selects pickup/equip. Both validate the wearable slot. Already worn items are not toggled by reuse. DressSpeed follows accepted requests; removal additionally observes DropDelay.
- Dress and Arm return Unit even on rejection. Request-acceptance messages are not server confirmation. Observe actual slots with a bounded wait when later work depends on completion.
- [UO.SetDress](API-UO-SetDress-en) · [UO.Dress](API-UO-Dress-en) · [UO.DressSavedSet](API-UO-DressSavedSet-en) · [UO.SetArm](API-UO-SetArm-en) · [UO.Arm](API-UO-Arm-en) · [UO.DressSpeed](API-UO-DressSpeed-en)

### Internal functions: from call to result

SetEquip reads GetEquips and stores a snapshot. Equip compares each saved slot, then obtains acceptance from EquipSavedItem or exact-serial UnequipItem. Failures are aggregated. Sending a request is not receiving its server response.

#### 1. Equip

Restores a previously saved named weapon and shield set.

Actual Integer Boolean: 1 = TRUE means every needed request was locally accepted or its slot already matched; 0 = FALSE means missing set, no connection or any rejected request. The Any registration permits this Integer. Not an ID, count or server confirmation.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0) selects use-item requests (initial mode); nonzero selects pickup/equip. Both validate the wearable slot. Already worn items are not toggled by reuse. DressSpeed follows accepted requests; removal additionally observes DropDelay.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `EquipSavedItem`.

#### 3. UnequipItem

An already matching serial is skipped without use/pickup. Missing items are not replaced by similar types. A failure does not undo earlier actions or prevent later attempts; no rollback. Requires a connection and loaded items; removal needs the real backpack.

Integer Boolean: 1 = TRUE means local acceptance; 0 = FALSE means rejection. Not server confirmation, an ID or a count. The server can reject later; inspect actual equipment after its reply.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnequipItem`.




## Examples

### Direct use

```vb
# Direct use
#
# Restores a previously saved named weapon and shield set.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # Save the requested set earlier in the same runtime state. Saving immediately before every
    # restore would overwrite the goal with current equipment.

    UO.Arm("battle")
END SUB
```

**Parameter and execution notes:**

- Save the requested set earlier in the same runtime state. Saving immediately before every restore would overwrite the goal with current equipment.

### Names and request mode

```vb
# Names and request mode
#
# Restores a previously saved named weapon and shield set.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # Nonzero equipfordress selects pickup/equip; 350 is DressSpeed in milliseconds. Settings
    # persist after the example. The server decides whether to equip/remove.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    UO.Arm("battle")
END SUB
```

**Parameter and execution notes:**

- Nonzero equipfordress selects pickup/equip; 350 is DressSpeed in milliseconds. Settings persist after the example. The server decides whether to equip/remove.

### Complete helper scenario

```vb
# Complete helper scenario
#
# Restores a previously saved named weapon and shield set.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # lasttarget must identify an item in the previously saved set. Slot 3 is shoes; 1 is the right
    # hand. AwaitSlot checks up to 20 times, 100 ms apart, without reissuing the command. It
    # confirms this one item, not the entire set.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    UO.Arm("battle")
    RETURN AwaitSlot(1, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Parameter and execution notes:**

- lasttarget must identify an item in the previously saved set. Slot 3 is shoes; 1 is the right hand. AwaitSlot checks up to 20 times, 100 ms apart, without reissuing the command. It confirms this one item, not the entire set.

---

[ru](API-UO-Arm) · [en](API-UO-Arm-en) · [uk](API-UO-Arm-uk) · [de](API-UO-Arm-de) · [fr](API-UO-Arm-fr) · [it](API-UO-Arm-it) · [es](API-UO-Arm-es) · [zh-tw](API-UO-Arm-zh-tw) · [ja](API-UO-Arm-ja) · [ko](API-UO-Arm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
