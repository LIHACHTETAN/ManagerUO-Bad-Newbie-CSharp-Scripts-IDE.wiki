# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes a named clothing record without removing clothes.

## Exact syntax

```text
UO.UnsetDress(name:String) -> Unit
```

## Parameters

- `name` — String set name, such as "travel" or "battle", case insensitive. Clothing and weapon stores are separate, so both may use the same name. Not an item ID or filename. Only SetDress permits omission: it saves the separate default set for DressSavedSet/EquipDressSet.

## Returns

Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes the record, not worn equipment.

## Behavior

- Clothing slots: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapon slots: 1 and 2 only. Hair, beard, backpack, mount and bank are excluded.
- Records serials of loaded items currently worn by self. Saving the same name replaces it. Empty slots matter: restoration removes an item from a slot saved as empty into the actual backpack. A completely empty saved set therefore removes equipment in its supported slots.
- Stored in runtime state. The command does not create a file or guarantee transfer to another profile/new runtime. Save the required set in the state being used. Persisting the overall client state is a separate mechanism.
- Only the named record is removed. Equipment, other names and the other kind of set are unchanged. Removing a missing record again is allowed. Both Unset commands require a name.
- [UO.SetDress](API-UO-SetDress-en) · [UO.Dress](API-UO-Dress-en) · [UO.DressSavedSet](API-UO-DressSavedSet-en) · [UO.SetArm](API-UO-SetArm-en) · [UO.Arm](API-UO-Arm-en) · [UO.DressSpeed](API-UO-DressSpeed-en)
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

SetEquip reads GetEquips and stores a snapshot. Equip compares each saved slot, then obtains acceptance from EquipSavedItem or exact-serial UnequipItem. Failures are aggregated. Sending a request is not receiving its server response.

#### 1. UnsetDress

Deletes a named clothing record without removing clothes.

C# void

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UnsetDress`.




## Examples

### Direct use

```vb
# Direct use
#
# Deletes a named clothing record without removing clothes.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # Only the named record is deleted; equipment stays worn.

    UO.UnsetDress("travel")
END SUB
```

**Parameter and execution notes:**

- Only the named record is deleted; equipment stays worn.

### Names and request mode

```vb
# Names and request mode
#
# Deletes a named clothing record without removing clothes.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # travel and battle are separate records. A same-named record of the other set kind remains.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**Parameter and execution notes:**

- travel and battle are separate records. A same-named record of the other set kind remains.

### Complete helper scenario

```vb
# Complete helper scenario
#
# Deletes a named clothing record without removing clothes.
#
# Unit: no value. Use a statement, not assignment or comparison with TRUE. Save/delete changes
# the record, not worn equipment.

SUB Main()
    # CleanupSets is fully defined and deletes two owned names. prefix builds record names, not
    # filesystem paths.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**Parameter and execution notes:**

- CleanupSets is fully defined and deletes two owned names. prefix builds record names, not filesystem paths.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
