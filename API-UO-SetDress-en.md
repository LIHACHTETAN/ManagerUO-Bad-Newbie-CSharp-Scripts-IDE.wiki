# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves the currently worn clothing and armor for later restoration.

## Exact syntax

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## Parameters

- `name` — String set name, such as "travel" or "battle", case insensitive. Clothing and weapon stores are separate, so both may use the same name. Not an item ID or filename. Only SetDress permits omission: it saves the separate default set for DressSavedSet/EquipDressSet.

## Returns

Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes the record, not worn equipment.

## Behavior

- Clothing slots: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapon slots: 1 and 2 only. Hair, beard, backpack, mount and bank are excluded.
- Records serials of loaded items currently worn by self. Saving the same name replaces it. Empty slots matter: restoration removes an item from a slot saved as empty into the actual backpack. A completely empty saved set therefore removes equipment in its supported slots.
- Stored in runtime state. The command does not create a file or guarantee transfer to another profile/new runtime. Save the required set in the state being used. Persisting the overall client state is a separate mechanism.
- [UO.SetDress](API-UO-SetDress-en) · [UO.Dress](API-UO-Dress-en) · [UO.DressSavedSet](API-UO-DressSavedSet-en) · [UO.SetArm](API-UO-SetArm-en) · [UO.Arm](API-UO-Arm-en) · [UO.DressSpeed](API-UO-DressSpeed-en)
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

SetEquip reads GetEquips and stores a snapshot. Equip compares each saved slot, then obtains acceptance from EquipSavedItem or exact-serial UnequipItem. Failures are aggregated. Sending a request is not receiving its server response.

#### 1. SetEquip

Saves the currently worn clothing and armor for later restoration.

C# void

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetEquip`.




## Examples

### Direct use

```vb
# Direct use
#
# Saves the currently worn clothing and armor for later restoration.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # Capture happens now with the desired items already worn; this does not equip backpack items.

    UO.SetDress("travel")
END SUB
```

**Parameter and execution notes:**

- Capture happens now with the desired items already worn; this does not equip backpack items.

### Names and request mode

```vb
# Names and request mode
#
# Saves the currently worn clothing and armor for later restoration.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # The same name is used in separate stores. SetDress() also saves a separate default set; it
    # does not select a named record.

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**Parameter and execution notes:**

- The same name is used in separate stores. SetDress() also saves a separate default set; it does not select a named record.

### Complete helper scenario

```vb
# Complete helper scenario
#
# Saves the currently worn clothing and armor for later restoration.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # SaveIfReady checks slot 3 (shoes) for clothing or 1 (right hand) for weapons. An empty slot
    # prevents overwriting. The helper returns 1/0; SetDress/SetArm do not.

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**Parameter and execution notes:**

- SaveIfReady checks slot 3 (shoes) for clothing or 1 (right hand) for weapons. An empty slot prevents overwriting. The helper returns 1/0; SetDress/SetArm do not.

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
