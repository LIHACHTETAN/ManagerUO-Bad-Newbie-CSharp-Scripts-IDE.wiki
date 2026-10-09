# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Toggles the active named search filter. It is useful to change the set of exceptions between mining, sorting and targeting without deleting the saved rules. This command does not perform the search itself.

## Exact syntax

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## Parameters

- `list` — An arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not serial of the container, and not the name of FindList. An empty string is also acceptable here "": disable named rules.

## Returns

Unit - no value. Use as a separate line without VAR result = and without checking =True. The command changes the local filter; does not return the number of items and does not send anything to the server.

## Behavior

- A non-existent name selects an empty filter. The late AddIgnoreList with this name will begin to act in the next searches. Regular Ignore(serial) continue to operate regardless of choice.
- The named list contains the rules graphic/type + hue, and the regular list Ignore contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible directly UseObject/MoveItem; This is not Hide and is not a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, where it is provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) clears one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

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

### Switch sorting mode

```vb
# Switch sorting mode
#
# Toggles the active named search filter. It is useful to change the set of exceptions between productions,
# sorting and selecting a target without deleting saved rules. The search itself is not
# performs.
#
# Unit - no value. Use as a separate line without VAR result = and without checking =True.
# The command changes the local filter; does not return the number of items and does not send anything
# server.

SUB Main()
    # SORT and sort are one list. The search selects the first allowed backpack object; saving name
    # can't stand it.

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**Parameter and execution notes:**

- SORT and sort are one list. The search selects the first allowed backpack object; saving the name does not transfer it.

### Disable rules type, saving the sets themselves

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # Gold is again acceptable as long as its serial is not separately ignored.
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**Parameter and execution notes:**

- An empty line disables only the named filter. To restore it later, pass the set name again.

### Prepare a filter after choosing a name

```vb
# Prepare a filter after choosing a name
#
# Toggles the active named search filter. It is useful to change the set of exceptions between productions,
# sorting and selecting a target without deleting saved rules. The search itself is not
# performs.
#
# Unit - no value. Use as a separate line without VAR result = and without checking =True.
# The command changes the local filter; does not return the number of items and does not send anything
# server.

SUB Main()
    # Before adding the rule, later is empty. After adding, no stack of gold passes the next one
    # search, even if it has just appeared.

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**Parameter and execution notes:**

- Before adding the rule, later is empty. Once added, no stack of gold passes the next search, even if it just appeared.

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
