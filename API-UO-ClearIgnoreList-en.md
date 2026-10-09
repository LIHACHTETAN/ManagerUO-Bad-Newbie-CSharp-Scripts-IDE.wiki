# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resets search exceptions. With the name - only one set type/hue. No arguments - all named sets and all serial added via Ignore. It is useful to start a new sort with clean rules.

## Exact syntax

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Parameters

- `list` — An arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not serial of the container, and not the name of FindList. Optional. Its absence means a general reset, not just the active list.

## Returns

Unit - no value. Use as a separate line without VAR result = and without checking =True. The command changes the local filter; does not return the number of items and does not send anything to the server.

## Behavior

- ClearIgnoreList("name") is equivalent in result to DeleteIgnoreList("name"). An empty string is not allowed here; to disable without deleting use SelectIgnoreList("").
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

### Clear the temporary set, keeping the rest

```vb
SUB Main()
    # Removed temporary, keep continues to exclude robes. The regular list serial is not cleared.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Parameter and execution notes:**

- Removed temporary, keep continues to exclude robes. The regular list serial is not cleared.

### Start searching without previous exceptions

```vb
SUB Main()
    # Without arguments, both types of exceptions are thrown. Old variables/arrays are not cleared. The new FindType regenerates the result.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Parameter and execution notes:**

- Without arguments, both types of exceptions are thrown. Old variables/arrays are not cleared. The new FindType regenerates the result.

### Replace the contents of a set

```vb
SUB Main()
    # The old sorting rules have been removed before new ones are added: all gold and only the 0x0044 coloring on the robe. Between separate commands, another script may see an intermediate state.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Parameter and execution notes:**

- The old sorting rules have been removed before new ones are added: all gold and only the 0x0044 coloring on the robe. Between separate commands, another script may see an intermediate state.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
