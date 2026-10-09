# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the definitions of one named search set or all AddFindList sets of the current runtime. Used before re-configuring filters to prevent rules from piling up.

## Exact syntax

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items. If the argument is missing, ALL AddFindList definitions in that runtime are removed.

## Returns

Unit: No return value. Do not assign the call to a variable and do not test it against TRUE/1. The state of the definitions can be inferred by UO.InfoFindList(); the search itself is launched separately via UO.FindList().

## Behavior

- The definitions are in the given script state runtime. Independent other runtime has its own set; Closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your set, first call ClearFindList("name"). Changing definitions does not clear already received FindItem/FindCount/GetFoundItems.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares exactly the saved text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine tries to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- A non-existent name is safe: nothing is deleted. The command does not remove game items, clear Ignore, or cancel movement.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. RegisterLegacyManualAliases

Registers the name and valid number of arguments.

All forms of this command return Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Without arguments, executes Clear of the entire group; with list deletes rows with a matching first field.

Works with the AddFindList group in the state.LegacyLists of the current runtime; does not send game packets.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

The examples below show the actual use of the definitions. Internal names C# are not called from BASIC.


## Examples

### Re-configuring one set

```vb
SUB BuildLoot()
    # Clearing only our set prevents duplicates when called again.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # The second call will replace the same rules, rather than adding two more.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- Inside BuildLoot, only loot is cleared. Other named sets of this script are preserved.

### Replace seasonal set, keep spare

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # The name is compared case-insensitively; reserve is saved.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- The SEASON register is not important. reserve remains; in season there is now only the new type/hue. After cleaning, the record is first added, then search by name is allowed.

### Full reset before new script mode

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # No argument: intentionally removing both sets.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Parameter and execution notes:**

- ClearFindList() affects all definitions of the current runtime, so a self-named form is usually better for a library procedure.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
