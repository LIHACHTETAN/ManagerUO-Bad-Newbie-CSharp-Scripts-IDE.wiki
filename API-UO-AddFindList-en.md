# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds the rule type/hue to the named set for UO.FindList. The set allows you to repeatedly search for several types of objects or bodies mobiles and set the priority of the types by the order of addition.

## Exact syntax

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items.
- `type` — An item's Graphic/type is either body mobile, rather than its serial. Usually Integer 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls.
- `color` — Hue of an object/body, not RGB. Integer 0..65535; 0 - regular hue 0, -1 or 0xFFFF - any. In AddFindList, omitting color means any hue when searching.

## Returns

Unit: No return value. Do not assign the call to a variable and do not test it against TRUE/1. The state of the definitions can be inferred by UO.InfoFindList(); the search itself is launched separately via UO.FindList().

## Behavior

- The definitions are in the given script state runtime. Independent other runtime has its own set; Closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your set, first call ClearFindList("name"). Changing definitions does not clear already received FindItem/FindCount/GetFoundItems.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares exactly the saved text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine tries to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- The arguments are stored immediately; the numeric type/hue is checked at FindList. AddFindList does not search for, carry items or add serial to Ignore.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. RegisterLegacyManualAliases

Registers the name and valid number of arguments.

All forms of this command return Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

In branch addfindlist connects the transferred fields via | and adds the entry to the end of the list.

Works with the AddFindList group in the state.LegacyLists of the current runtime; does not send game packets.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

The examples below show the actual use of the definitions. Internal names C# are not called from BASIC.


## Examples

### Prepare your own loot set and get results

```vb
SUB BuildLoot()
    # Clearing only our set prevents duplicates when called again.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: loaded world objects; 2: radius, -1: any notoriety.
    # FALSE: first gold, then second type; maxZ=5; Ignore is valid.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**Parameter and execution notes:**

- 0x0EED - gold, 0x0F7A - second graphic of the set. If the server data is different, replace graphics. The complete BuildLoot procedure is given above.
- FindCount(item) reads the number of units of a particular stack; GetFoundItems contains distinct serial. This example does not perform any transfer.

### Search only for an item of the desired color in the backpack

```vb
SUB Main()
    UO.ClearFindList("colored")
    # Replace type and hue with the values of your item.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0044 filters hue; this is not serial. backpack searches for the direct contents of the backpack. AddObject saves the selected object under a name in this runtime.

### Body types and multiple values notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: distance is more important than the order of two body.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**Parameter and execution notes:**

- In each entry, the missing color means any hue. The line "5|6" allows two codes notoriety; this filter excludes the usual Item. Search does not attack or launch Follow.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
