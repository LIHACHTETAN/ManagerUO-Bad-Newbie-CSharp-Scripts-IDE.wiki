# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Outputs saved AddFindList definitions to the client's local log. Useful for checking name, order, type and hue after adding or removing rules. Does not show objects found in the world.

## Exact syntax

```text
UO.InfoFindList() -> Unit
```

## Parameters

No parameters.

## Returns

Unit: No return value. Do not assign the call to a variable and do not test it against TRUE/1. The state of the definitions can be inferred by UO.InfoFindList(); the search itself is launched separately via UO.FindList().

## Behavior

- Does not accept arguments; prints all sets of the current runtime on one line.
- The entry list|type|color has no color if AddFindList was called with two arguments. " | " is used between records. Numeric literals are displayed in decimal text; the order corresponds to addition.
- Does not run FindList and does not change FindItem/FindCount. For an empty store, an empty string is passed to the message channel; this is not an explicit "list is empty" message.
- The definitions are in the given script state runtime. Independent other runtime has its own set; Closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your set, first call ClearFindList("name"). Changing definitions does not clear already received FindItem/FindCount/GetFoundItems.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares exactly the saved text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine tries to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Connects the saved rows of the group AddFindList through " | ".

The received text is sent to SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Sends text via bridge.Print with systemMessageColor.

FontColor is used by another command, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

For machine processing of search results, use GetFoundItems rather than InfoFindList text parsing.


## Examples

### Check created rules

```vb
SUB BuildLoot()
    # Clearing only our set prevents duplicates when called again.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- For this set the line loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. This is type, not serial of the found item.

### Compare definitions before and after removal

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Definitions are derived here, even if there are no such things in the world.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Parameter and execution notes:**

- The output Before/After allows you to see the removal of only one color; other named sets will also be shown if they exist.

### Distinguish between rules and the actual existence of things

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # First, a description of the rules, then a separate search in the backpack.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Parameter and execution notes:**

- The presence of the line stock|3821 confirms the rule, but not the presence of gold. The quantity serial and the sum of units are read after a successful search.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
