# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the total units captured by the latest search.

## Exact syntax

```text
UO.FindFullQuantity() -> Any
```

## Parameters

No parameters.

## Returns

Integer — sum of max(1, Amount) for the found items, plus 1 for each found mobile. No results: 0. Two stacks of 50 give 100, while FindCount() gives 2. This total is a snapshot taken during the search.

## Behavior

- The regular FindType forms with 1–5 arguments, FindTypeEx and Count/CountEx/CountGround replace this script’s search results. A search with no matches clears the snapshot. Save any value needed after another search.
- These calls do not start a search, open containers, move items or send packets. They use data already loaded by the client. FindCount(id) needs no prior search and does not change its results.
- FindItem/FindCount()/FindFullQuantity are search snapshots. FindQuantity and FindCount(id) read the current object amount; an item may change or disappear after the search.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the total number of units in the last search snapshot. At this stage `FindFullQuantity` are called. The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot. A new search with no matches resets FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

The `FindFullQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindFullQuantity`.

Result of the external command: Integer - the sum of max(1, Amount) of items found; Each character found adds 1. 0 no matches. Two stacks of 50 yield 100, and FindCount yields 2. This is a snapshot at the time of the search, not a constantly updated amount.


## Examples

### Read a gold search

```vb
# Read a gold search
#
# Reads the total units captured by the latest search.
#
# Integer — sum of max(1, Amount) for the found items, plus 1 for each found mobile. No results:
# 0. Two stacks of 50 give 100, while FindCount() gives 2. This total is a snapshot taken during
# the search.

SUB Main()
    # type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this
    # FindType form. value stores the chosen command’s result, and STR displays it.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this FindType form. value stores the chosen command’s result, and STR displays it.

### Compare objects, one stack and all units

```vb
# Compare objects, one stack and all units
#
# Reads the total units captured by the latest search.
#
# Integer — sum of max(1, Amount) for the found items, plus 1 for each found mobile. No results:
# 0. Two stacks of 50 give 100, while FindCount() gives 2. This total is a snapshot taken during
# the search.

SUB Main()
    # The four readings follow the same search. With two stacks of 50: object count=2, first
    # stack=50, total=100. FindItem is the unique ID of the first stack, not its type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Parameter and execution notes:**

- The four readings follow the same search. With two stacks of 50: object count=2, first stack=50, total=100. FindItem is the unique ID of the first stack, not its type.

### Keep a result before another search

```vb
# Keep a result before another search
#
# Reads the total units captured by the latest search.
#
# Integer — sum of max(1, Amount) for the found items, plus 1 for each found mobile. No results:
# 0. Two stacks of 50 give 100, while FindCount() gives 2. This total is a snapshot taken during
# the search.

SUB Main()
    # The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces
    # the snapshot. saved retains the earlier value; the final reading uses the new result.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindFullQuantity()))
END SUB
```

**Parameter and execution notes:**

- The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces the snapshot. saved retains the earlier value; the final reading uses the new result.

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
