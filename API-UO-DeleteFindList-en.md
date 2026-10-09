# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes all definitions that match the specified prefix list, list/type, or list/type/color. Allows you to remove one type of item or a specific hue, while maintaining the rest of the set rules.

## Exact syntax

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items.
- `type` — An item's Graphic/type is either body mobile, rather than its serial. Usually Integer 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls. To delete, the field text is compared; skipping deletes all name entries.
- `color` — Hue of an object/body, not RGB. Integer 0..65535; 0 - regular hue 0, -1 or 0xFFFF - any. In AddFindList, omitting color means any hue when searching. For deletion, this is a literal field, not wildcard: -1 only deletes records with -1 explicitly saved. Skipping color deletes all list/type entries regardless of hue.

## Returns

Unit: No return value. Do not assign the call to a variable and do not test it against TRUE/1. The state of the definitions can be inferred by UO.InfoFindList(); the search itself is launched separately via UO.FindList().

## Behavior

- The definitions are in the given script state runtime. Independent other runtime has its own set; Closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your set, first call ClearFindList("name"). Changing definitions does not clear already received FindItem/FindCount/GetFoundItems.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares exactly the saved text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine tries to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- DeleteFindList(list,type,-1) does not delete the two-parameter record AddFindList(list,type): it does not have a third field. Matched duplicates are all deleted; a non-existent match doesn't change anything.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

In branch deletefindlist calls RemoveAll for group AddFindList.

Does not affect the last search results.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Splits a saved entry by | and compares as many first fields as there are arguments passed.

Case-insensitive string comparison; numeric representations are not normalized.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Rules are deleted, not found objects; moving items requires a separate call.


## Examples

### Eliminate all colors of the same type

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot remains 0x0F7A; searching by name is still valid.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Parameter and execution notes:**

- Two arguments remove both gold entries: any hue, and hue 0x0044.

### Remove only one hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # We delete only the rule hue 0x0044, leaving the rule hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- Three arguments: colors, graphic gold, specific hue. Only hue 0 remains. In other sets such graphic is not deleted.

### Delete an entire set and create a replacement

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # We no longer call FindList("old"): this is already an unknown name.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- One argument deletes all old entries. If the rules were specified by the line "0x0190", delete them with the same line or delete the set by name.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
