# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the entire named filter or selected rules within it. Use when a specific type or hue needs to be allowed back into the search, while keeping other exclusions.

## Exact syntax

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parameters

- `list` — An arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not serial of the container, and not the name of FindList.
- `type` — Graphic/type item or body mobile. For example, 0x0EED is gold, 0x0191 is a female human body. Number or numeric string ("0x0EED", "3821"); -1/other negative/0xFFFF - any type. Values ​​greater than 65535 are not allowed. For multiple type, add multiple rules. If not transferred, delete the entire list; if transmitted without color - all the rules of this particular type.
- `color` — Hue: 0 - unpainted only, 0x0044 - example of exact color; negative or 0xFFFF - any. Values ​​greater than 65535 are not allowed. In Add the default is -1. Type and hue within one rule are connected by an AND condition; different rules - OR. When deleting, sets the exact rule mask; -1 removes the "any color" rule rather than all individual colors.

## Returns

Unit - no value. Use as a separate line without VAR result = and without checking =True. The command changes the local filter; does not return the number of items and does not send anything to the server.

## Behavior

- The number 3821 and the string "0x0EED" denote one type. Deleting a non-existent rule does not change anything. The name of the selected list is retained even if the list itself is deleted; it becomes empty.
- The named list contains the rules graphic/type + hue, and the regular list Ignore contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible directly UseObject/MoveItem; This is not Hide and is not a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, where it is provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) clears one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Parses the list name and numeric arguments; calls Add/Remove/Clear or changes SelectedIgnoreList.

Unit: no value. Does not query the server and does not move items.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

Search gets an immutable snapshot of the selected list once.

The serial set does not grow when new items are loaded. An empty name disables the named filter.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Checks exact type/hue and masks of any type/hue.

Number pairs are checked without parsing strings on each object.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Combines the rules of the selected list with the serial filter and other search conditions.

The excluded object is not included in the new result/counter.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Applies a snapshot of the same named filter to the rows of the selected FindList.

The includeIgnored mode bypasses both named rules and serial exceptions.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

The examples separate list configuration from list inclusion and from search. The names of the lists are arbitrary; 0x0EED is graphic of gold, not ID of a separate stack.


## Examples

### Delete entire set

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Now the result depends on the world and the usual serial exceptions.
END SUB
```

**Parameter and execution notes:**

- Only temporary is deleted. Other lists and Ignore(serial) are retained.

### Allow all colorings of one type

```vb
SUB Main()
    # Both robe rules have been removed, but the gold rule remains. A general rule -1,type-any of another type, if added, is not deleted itself.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Parameter and execution notes:**

- Both robe rules have been removed, but the gold rule remains. A general rule -1,type-any of another type, if added, is not deleted itself.

### Remove only the exact color rule

```vb
SUB Main()
    # 68 = 0x0044: the number forms are the same. Undyed robes remain excluded. If there is also a rule for this type with hue=-1, it will continue to exclude the color 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Parameter and execution notes:**

- 68 = 0x0044: the number forms are the same. Undyed robes remain excluded. If there is also a rule for this type with hue=-1, it will continue to exclude the color 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
