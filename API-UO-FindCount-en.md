# UO.FindCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Counts search objects, or reads the amount in one stack by its ID.

## Exact syntax

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```

## Parameters

- `id` — Optional only for FindCount. Serial of one item: Integer, decimal/hexadecimal string, lasttarget, lastobject, backpack or a name assigned with AddObject. Pass an ID, not a graphic/type. Unknown names return 0; self resolves the character and therefore gives 0 here. With no argument, read the search object count instead.

## Returns

Integer — FindCount() returns the number of found objects: one stack counts as one item. FindCount(id) returns the current Amount of that item’s stack; unavailable/deleted IDs and mobiles return 0. A nonstackable item normally has Amount=1. Neither form returns an ID, type or Boolean.

## Behavior

- The regular FindType forms with 1–5 arguments, FindTypeEx and Count/CountEx/CountGround replace this script’s search results. A search with no matches clears the snapshot. Save any value needed after another search.
- These calls do not start a search, open containers, move items or send packets. They use data already loaded by the client. FindCount(id) needs no prior search and does not change its results.
- FindItem/FindCount()/FindFullQuantity are search snapshots. FindQuantity and FindCount(id) read the current object amount; an item may change or disappear after the search.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. FindCount

Reads the number of ones in the specified stack if ID is passed. The form without arguments retains a separate meaning: the number of objects of the last search. At this stage `FindCount` are called. FindCount(id) is equivalent to reading GetQuantity(id), does not trigger a search, and does not modify FindItem/FindCount()/FindFullQuantity/GetFoundItems. ID means serial of a specific item, not type. The change in quantity is reflected in the next call to FindCount(id). The quantity in the removed item is 0; it does not automatically search for another stack. The original compatibility without arguments is preserved: FindCount() counts objects. Help Stealth:  ; FindQuantity() reads one stack found, FindFullQuantity() sums the ones from the last search. The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot. A new search with no matches resets FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

```csharp
public int FindCount() => bridge.FindCount();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindCount`.

#### 2. FindCount

The `FindCount` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetQuantity` are called.

```csharp
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindCount`.

#### 3. FindCount

The `FindCount` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int FindCount() => _findCount;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `FindCount`.

#### 4. GetQuantity

The `GetQuantity` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetQuantity`.

Result of the external command: Integer: FindCount(id) - the number of units in the specified stack (Amount); a normal single item gives 1, an unknown/removed item, erroneous alias or Mobile gives 0. FindCount() without ID is the number of objects in the last search: one stack is considered one object regardless of Amount. For example, three stacks of 20, 50 and 100: FindCount()=3, FindCount(ID of the second stack)=50, FindFullQuantity()=170.


## Examples

### Read a gold search

```vb
# Read a gold search
#
# Counts search objects, or reads the amount in one stack by its ID.
#
# Integer — FindCount() returns the number of found objects: one stack counts as one item.
# FindCount(id) returns the current Amount of that item’s stack; unavailable/deleted IDs and
# mobiles return 0. A nonstackable item normally has Amount=1. Neither form returns an ID, type
# or Boolean.

SUB Main()
    # type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this
    # FindType form. value stores the chosen command’s result, and STR displays it.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindCount()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- type=0x0EED is gold; color=-1 allows any hue; backpack selects direct contents in this FindType form. value stores the chosen command’s result, and STR displays it.

### Compare objects, one stack and all units

```vb
# Compare objects, one stack and all units
#
# Counts search objects, or reads the amount in one stack by its ID.
#
# Integer — FindCount() returns the number of found objects: one stack counts as one item.
# FindCount(id) returns the current Amount of that item’s stack; unavailable/deleted IDs and
# mobiles return 0. A nonstackable item normally has Amount=1. Neither form returns an ID, type
# or Boolean.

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
# Counts search objects, or reads the amount in one stack by its ID.
#
# Integer — FindCount() returns the number of found objects: one stack counts as one item.
# FindCount(id) returns the current Amount of that item’s stack; unavailable/deleted IDs and
# mobiles return 0. A nonstackable item normally has Amount=1. Neither form returns an ID, type
# or Boolean.

SUB Main()
    # The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces
    # the snapshot. saved retains the earlier value; the final reading uses the new result.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindCount()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindCount()))
END SUB
```

**Parameter and execution notes:**

- The first type is gold; 0x0F7A selects a different reagent type. The second FindType replaces the snapshot. saved retains the earlier value; the final reading uses the new result.

### Read an item directly by ID

```vb
# Read an item directly by ID
#
# Counts search objects, or reads the amount in one stack by its ID.
#
# Integer — FindCount() returns the number of found objects: one stack counts as one item.
# FindCount(id) returns the current Amount of that item’s stack; unavailable/deleted IDs and
# mobiles return 0. A nonstackable item normally has Amount=1. Neither form returns an ID, type
# or Boolean.

SUB Main()
    # lasttarget must refer to an item already selected in the game. No new target cursor appears.
    # FindCount(id) reads that item’s current stack, returning 0 when unavailable; it leaves the
    # search snapshot intact.

    VAR id = lasttarget
    VAR amount = UO.FindCount(id)
    UO.Print(STR(amount))
END SUB
```

**Parameter and execution notes:**

- lasttarget must refer to an item already selected in the game. No new target cursor appears. FindCount(id) reads that item’s current stack, returning 0 when unavailable; it leaves the search snapshot intact.

---

[ru](API-UO-FindCount) · [en](API-UO-FindCount-en) · [uk](API-UO-FindCount-uk) · [de](API-UO-FindCount-de) · [fr](API-UO-FindCount-fr) · [it](API-UO-FindCount-it) · [es](API-UO-FindCount-es) · [zh-tw](API-UO-FindCount-zh-tw) · [ja](API-UO-FindCount-ja) · [ko](API-UO-FindCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
