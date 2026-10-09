# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

List of loaded objects recognized by the client as houses/multi.

## Exact syntax

```text
UO.GetMultis() -> Any
```

## Parameters

No parameters.

## Returns

Array<Integer> - serial world items for which IsHouse returns 1. Empty Array if there are no such objects. This is ID houses, not a list of graphics components, not coordinates, and not a list of all houses on the server.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- Data is read from loaded world items. For components of one house, use GetMultiAllParts(serial).

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

List of loaded objects recognized by the client as home/multi. At this stage, `GetWorldItems`, `IsHouse` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. Data is read from loaded world items. For components of one house, use GetMultiAllParts(serial).

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

The `GetWorldItems` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWorldItems`.

#### 3. IsHouse

The `IsHouse` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IsHouse`.

Result of the external command: Array<Integer> - serial world objects, for which IsHouse returns 1. Empty Array if there are no such objects. This is ID houses, not a list of graphics components, not coordinates, and not a list of all houses on the server.


## Examples

### Get list size

```vb
# Get list size
#
# List of loaded objects recognized by the client as houses/multi.
#
# Array<Integer> - serial world items for which IsHouse returns 1. Empty Array if there are no
# such objects. This is ID houses, not a list of graphics components, not coordinates, and not a
# list of all houses on the server.

SUB Main()
    # There are no parameters; the loaded items of houses/multi are selected.
    # Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives
    # 0.

    # There are no parameters; the loaded items of houses/multi are selected.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- There are no parameters; the loaded items of houses/multi are selected.
- Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives 0.

### Bypass all found ID

```vb
# Bypass all found ID
#
# List of loaded objects recognized by the client as houses/multi.
#
# Array<Integer> - serial world items for which IsHouse returns 1. Empty Array if there are no
# such objects. This is ID houses, not a list of graphics components, not coordinates, and not a
# list of all houses on the server.

SUB Main()
    # There are no parameters; the loaded items of houses/multi are selected.
    # items[i] - numeric serial. Hex is used for output only. The loop does not access the last
    # index.

    # There are no parameters; the loaded items of houses/multi are selected.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- There are no parameters; the loaded items of houses/multi are selected.
- items[i] - numeric serial. Hex is used for output only. The loop does not access the last index.

### Check first entry before reading

```vb
# Check first entry before reading
#
# List of loaded objects recognized by the client as houses/multi.
#
# Array<Integer> - serial world items for which IsHouse returns 1. Empty Array if there are no
# such objects. This is ID houses, not a list of graphics components, not coordinates, and not a
# list of all houses on the server.

SUB Main()
    # There are no parameters; the loaded items of houses/multi are selected.
    # Two different things are checked: the record in the snapshot and the existence of the object
    # now. Order without explicit sorting does not mean closeness.

    # There are no parameters; the loaded items of houses/multi are selected.
    VAR items = UO.GetMultis()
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

- There are no parameters; the loaded items of houses/multi are selected.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
