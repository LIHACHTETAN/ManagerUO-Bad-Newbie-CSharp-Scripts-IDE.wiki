# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the current amount of the first search result.

## Exact syntax

```text
UO.FindQuantity() -> Any
```

## Parameters

No parameters.

## Returns

Integer — current Amount of the item identified by FindItem(); 1 for an existing mobile, 0 for an unavailable/deleted object. Other stacks are not added. This value is read at call time.

## Behavior

- The regular FindType forms with 1–5 arguments, FindTypeEx and Count/CountEx/CountGround replace this script’s search results. A search with no matches clears the snapshot. Save any value needed after another search.
- These calls do not start a search, open containers, move items or send packets. They use data already loaded by the client. FindCount(id) needs no prior search and does not change its results.
- FindItem/FindCount()/FindFullQuantity are search snapshots. FindQuantity and FindCount(id) read the current object amount; an item may change or disappear after the search.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the current quantity in the first search result. At this stage `FindQuantity` are called. The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot. A new search with no matches resets FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

The `FindQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindQuantity`.

External command summary: Integer - current Amount of an item with serial FindItem, 1 for an existing character, 0 for a missing/deleted object. Other found stacks are not cumulative. Unlike FindFullQuantity, the quantity is read from the current object when called.


## Examples

### Read a gold search

```vb
# Read a gold search
#
# Reads the current amount of the first search result.
#
# Integer — current Amount of the item identified by FindItem(); 1 for an existing mobile, 0 for
# an unavailable/deleted object. Other stacks are not added. This value is read at call time.

SUB Main()
    # type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this
    # FindType form. value stores the chosen command’s result, and STR displays it.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this FindType form. value stores the chosen command’s result, and STR displays it.

### Compare objects, one stack and all units

```vb
# Compare objects, one stack and all units
#
# Reads the current amount of the first search result.
#
# Integer — current Amount of the item identified by FindItem(); 1 for an existing mobile, 0 for
# an unavailable/deleted object. Other stacks are not added. This value is read at call time.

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
# Reads the current amount of the first search result.
#
# Integer — current Amount of the item identified by FindItem(); 1 for an existing mobile, 0 for
# an unavailable/deleted object. Other stacks are not added. This value is read at call time.

SUB Main()
    # The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces
    # the snapshot. saved retains the earlier value; the final reading uses the new result.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindQuantity()))
END SUB
```

**Parameter and execution notes:**

- The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces the snapshot. saved retains the earlier value; the final reading uses the new result.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
