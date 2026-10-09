# UO.GetFindedList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates a copy of the list ID of the last regular search.

## Exact syntax

```text
UO.GetFindedList(UserList:Any) -> Any
```

## Parameters

- `UserList` — Required compatibility argument. In the current implementation, it is not populated or modified: the list is returned as the result of the command. You can transfer 0. For a form without arguments, use GetFoundItems.

## Returns

Array<Integer> is a separate array serial/ID in the order of the last search. Empty Array if there were no matches. Does not contain graphic, hue or Amount. Changing the returned array does not edit the saved search list.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches resets FindItem, FindCount, and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Creates a copy of the list ID of the last regular search. At this stage `GetFoundItems` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot. A new search with no matches resets FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

```csharp
case "getfindedlist":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

The `GetFoundItems` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetFoundItems`.

Result of the external command: Array<Integer> - a separate array serial/ID in the order of the last search. Empty Array if there were no matches. Does not contain graphic, hue or Amount. Changing the returned array does not edit the saved search list.


## Examples

### Get list size

```vb
# Get list size
#
# Creates a copy of the list ID of the last regular search.
#
# Array<Integer> is a separate array serial/ID in the order of the last search. Empty Array if
# there were no matches. Does not contain graphic, hue or Amount. Changing the returned array
# does not edit the saved search list.

SUB Main()
    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output
    # parameter.
    # Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives
    # 0.

    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives 0.

### Bypass all found ID

```vb
# Bypass all found ID
#
# Creates a copy of the list ID of the last regular search.
#
# Array<Integer> is a separate array serial/ID in the order of the last search. Empty Array if
# there were no matches. Does not contain graphic, hue or Amount. Changing the returned array
# does not edit the saved search list.

SUB Main()
    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output
    # parameter.
    # items[i] - numeric serial. Hex is used for output only. The loop does not access the last
    # index.

    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
- items[i] - numeric serial. Hex is used for output only. The loop does not access the last index.

### Check first entry before reading

```vb
# Check first entry before reading
#
# Creates a copy of the list ID of the last regular search.
#
# Array<Integer> is a separate array serial/ID in the order of the last search. Empty Array if
# there were no matches. Does not contain graphic, hue or Amount. Changing the returned array
# does not edit the saved search list.

SUB Main()
    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output
    # parameter.
    # Two different things are checked: the record in the snapshot and the existence of the object
    # now. Order without explicit sorting does not mean closeness.

    # The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Parameter and execution notes:**

- The usual FindType for the gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

---

[ru](API-UO-GetFindedList) · [en](API-UO-GetFindedList-en) · [uk](API-UO-GetFindedList-uk) · [de](API-UO-GetFindedList-de) · [fr](API-UO-GetFindedList-fr) · [it](API-UO-GetFindedList-it) · [es](API-UO-GetFindedList-es) · [zh-tw](API-UO-GetFindedList-zh-tw) · [ja](API-UO-GetFindedList-ja) · [ko](API-UO-GetFindedList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
