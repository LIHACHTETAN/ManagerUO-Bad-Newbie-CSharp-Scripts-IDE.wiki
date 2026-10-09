# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Shows specific ID added to the serial filter via Ignore. Helps to check which items have already been processed and are excluded from the re-search. The named rules type/hue from AddIgnoreList are not included in this array.

## Exact syntax

```text
UO.GetIgnoreList() -> Any
```

## Parameters

No parameters.

## Returns

Array<Integer> — serial from the Ignore list in ascending numerical order ID. Empty Array when the list is empty. ID may no longer exist in the world; These are search rules, not a list of visible items.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- In the client, the set belongs to the general state of the profile scripts. The array is a copy of: IgnoreOff(serial) clears one exception, IgnoreReset clears all serial. They do not disable the selected type/hue rules; they require SelectIgnoreList, DeleteIgnoreList or ClearIgnoreList. GetContent/GetEquipment and GetWorldItems without arguments do not apply this filter themselves.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Shows specific ID added to the serial filter via Ignore. Helps to check which items have already been processed and are excluded from the re-search. The named rules type/hue from AddIgnoreList are not included in this array. At this stage `GetIgnoreList` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. In the client, the set belongs to the general state of the profile scripts. The array is a copy: IgnoreOff(serial) clears one exception, IgnoreReset clears all serial. They do not disable the selected type/hue rules; they require SelectIgnoreList, DeleteIgnoreList or ClearIgnoreList. GetContent/GetEquipment and GetWorldItems without arguments do not apply this filter themselves.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

The `GetIgnoreList` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `IgnoredSerials` is read or changed.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetIgnoreList`.

Result of the external command: Array<Integer> - serial from the Ignore list in ascending numerical order ID. Empty Array when the list is empty. ID may no longer exist in the world; These are search rules, not a list of visible items.


## Examples

### Get list size

```vb
# Get list size
#
# Shows specific ID added to the serial filter via Ignore. Helps to check which items have
# already been processed and are excluded from the re-search. The named rules type/hue from
# AddIgnoreList are not included in this array.
#
# Array<Integer> — serial from the Ignore list in ascending numerical order ID. Empty Array when
# the list is empty. ID may no longer exist in the world; These are search rules, not a list of
# visible items.

SUB Main()
    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does
    # not mean that there are no named rules type/hue.
    # Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives
    # 0.

    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
- Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives 0.

### Bypass all found ID

```vb
# Bypass all found ID
#
# Shows specific ID added to the serial filter via Ignore. Helps to check which items have
# already been processed and are excluded from the re-search. The named rules type/hue from
# AddIgnoreList are not included in this array.
#
# Array<Integer> — serial from the Ignore list in ascending numerical order ID. Empty Array when
# the list is empty. ID may no longer exist in the world; These are search rules, not a list of
# visible items.

SUB Main()
    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does
    # not mean that there are no named rules type/hue.
    # items[i] - numeric serial. Hex is used for output only. The loop does not access the last
    # index.

    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
- items[i] - numeric serial. Hex is used for output only. The loop does not access the last index.

### Check first entry before reading

```vb
# Check first entry before reading
#
# Shows specific ID added to the serial filter via Ignore. Helps to check which items have
# already been processed and are excluded from the re-search. The named rules type/hue from
# AddIgnoreList are not included in this array.
#
# Array<Integer> — serial from the Ignore list in ascending numerical order ID. Empty Array when
# the list is empty. ID may no longer exist in the world; These are search rules, not a list of
# visible items.

SUB Main()
    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does
    # not mean that there are no named rules type/hue.
    # Two different things are checked: the record in the snapshot and the existence of the object
    # now. Order without explicit sorting does not mean closeness.

    # There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
    VAR items = UO.GetIgnoreList()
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

- There are no parameters; a snapshot of obvious serial exceptions is read. An empty array does not mean that there are no named rules type/hue.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
