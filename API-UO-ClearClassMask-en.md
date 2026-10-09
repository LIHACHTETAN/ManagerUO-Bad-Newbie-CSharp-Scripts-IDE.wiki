# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes one custom equipment rule or all rules of the current script runtime. Useful before reconfiguring sets or disabling temporary priority.

## Exact syntax

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Parameters

- `name` — Optional name passed to SetClassMask. Case is not important. Without arguments, all rules for this runtime are deleted. This is not a priority string: "mage|tank" is not allowed here; remove one at a time or call without arguments.

## Returns

Integer — number of deleted rules. With the name 1 means deleted, 0 - there was no such rule. Returns 0..N without arguments, not a boolean flag. Therefore, compare the overall result with > 0, and not with true.

## Behavior

- Does not cancel an attack that has already been sent and does not stop the script. Does not change character equipment.
- After deletion, the name remains unknown to the next AttackNearest. Remove it also from classMask or register again; an unknown name blocks all selection.
- Other people's runtime and their rules are not affected. For a regular search without classes, use classMask=-1 rather than the empty mandatory clothing set.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ClearClassMask

Deletes an entry or clears the dictionary of this runtime under lock.

Returns the number of deleted records.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

A snapshot of the rules of a selection already in progress remains unchanged; the next call will see a new set.


## Examples

### Remove the temporary class and use the remaining one

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # The row no longer contains the deleted name.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- Removal does not switch weapons or end the fight. It only changes further classification.

### Recreate all rules for another task

```vb
SUB Main()
    # We delete the old rules of only this runtime, then create new ones.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- removed — number of deleted rules. A new set is created in the same runtime, without restarting the client.

### Reset the rules and go to the normal nearest target

```vb
SUB Main()
    # Resetting does not cancel the old attack; it influences future choices.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Explicitly disable the clothing filter.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Parameter and execution notes:**

- Do not pass the remote name: the result would be 0. -1 only disables clothing; other filters continue to work.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
