# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color. The rule is set by type and hue, therefore it applies to all suitable objects, including those that appeared later. After setup, enable dialing via SelectIgnoreList.

## Exact syntax

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parameters

- `list` — An arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not serial of the container, and not the name of FindList.
- `type` — Graphic/type item or body mobile. For example, 0x0EED is gold, 0x0191 is a female human body. Number or numeric string ("0x0EED", "3821"); -1/other negative/0xFFFF - any type. Values ​​greater than 65535 are not allowed. For multiple type, add multiple rules.
- `color` — Hue: 0 - unpainted only, 0x0044 - example of exact color; negative or 0xFFFF - any. Values ​​greater than 65535 are not allowed. In Add the default is -1. Type and hue within one rule are connected by an AND condition; different rules - OR.

## Returns

Unit - no value. Use as a separate line without VAR result = and without checking =True. The command changes the local filter; does not return the number of items and does not send anything to the server.

## Behavior

- Adds to the list specified by the FIRST argument, regardless of the currently selected list. Repeated numerically identical pairs are not duplicated.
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

### Skip all stacks of gold when searching on the ground

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # We are looking for any remaining type, and not for specific gold.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Parameter and execution notes:**

- loot_skip is the name of the set. The omitted color means any hue. FindType returns hex - the string ID or the empty string; here the result is stored under next_loot and the item is not moved. Searching for land can also find mobile.

### Exclude only one color of the robe

```vb
SUB Main()
    # 0x1F03 - graphic robes; 0x0044 is an example of a protected color. Robu another hue search allows. This is protection from selection by filtering search, not from direct MoveItem over the well-known ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x1F03 - graphic robes; 0x0044 is an example of a protected color. Robu another hue search allows. This is protection from selection by filtering search, not from direct MoveItem over the well-known ID.

### Create two independent sets and include one

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # For now, only gold has been excluded. This is not a union of two lists.
    UO.SelectIgnoreList("skip_robes")
    # Robes are now excluded; the gold filter is no longer active.
END SUB
```

**Parameter and execution notes:**

- Rules are stored in both lists. To exclude both gold and robes at the same time, add both type to one list.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
