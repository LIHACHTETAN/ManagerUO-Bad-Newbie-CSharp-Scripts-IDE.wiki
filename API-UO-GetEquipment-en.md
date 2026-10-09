# UO.GetEquipment

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the list of equipment on non-zero object layers.

## Exact syntax

```text
UO.GetEquipment(ID:Any) -> Any
```

## Parameters

- `ID` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type. The lines my/backpack select the backpack. Only explicit 0, "0" or "ground" select land. An unknown alias, a missing backpack, a negative ID, or an inappropriate value type results in an empty array.

## Returns

Array<Integer> - serial of each item whose Container is equal to ID and Layer is not equal to Invalid. For ground/0, an empty Array is returned. Without entries, an empty Array is returned. The list contains ID, not type and no layers.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- There is no recursive traversal of nested bags, sorting by distance, or Ignore or FindDistance/FindVertical filter. The snapshot of the regular FindType does not change.
- GetEquipment(self) includes the knapsack and other known non-zero layers; the mere fact of a layer does not mean a weapon or armor being worn. GetContent(self) can include equipment because its parent is a character.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the list of equipment on non-zero object layers. At this stage, `GetEquipment`, `GetContent` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. There is no recursive traversal of nested bags, sorting by distance, or Ignore or FindDistance/FindVertical filter. The photo of the regular FindType does not change. GetEquipment(self) includes the backpack and other known non-zero layers; The mere fact of a layer does not mean a weapon or armor being worn. GetContent(self) can include equipment because its parent is a character.

```csharp
case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetObject

The `GetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 3. GetObject

The `GetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 4. GetObject

The `GetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetObject`.

#### 5. GetObject

The `GetObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; function `GetObject`.

#### 6. GetEquipment

The `GetEquipment` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetEquipment`.

#### 7. GetContent

The `GetContent` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetContent`.

The result of the external command: Array<Integer> - serial of each item whose Container is equal to ID and Layer is not equal to Invalid. For ground/0, an empty Array is returned. Without entries, an empty Array is returned. The list contains ID, not type and no layers.


## Examples

### Get list size

```vb
# Get list size
#
# Reads the list of equipment on non-zero object layers.
#
# Array<Integer> - serial of each item whose Container is equal to ID and Layer is not equal to
# Invalid. For ground/0, an empty Array is returned. Without entries, an empty Array is
# returned. The list contains ID, not type and no layers.

SUB Main()
    # ID="self" - current character, his direct items with non-zero Layer are selected.
    # Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives
    # 0.

    # ID="self" - current character, his direct items with non-zero Layer are selected.
    VAR items = UO.GetEquipment('self')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- ID="self" - current character, his direct items with non-zero Layer are selected.
- Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives 0.

### Bypass all found ID

```vb
# Bypass all found ID
#
# Reads the list of equipment on non-zero object layers.
#
# Array<Integer> - serial of each item whose Container is equal to ID and Layer is not equal to
# Invalid. For ground/0, an empty Array is returned. Without entries, an empty Array is
# returned. The list contains ID, not type and no layers.

SUB Main()
    # ID="self" - current character, his direct items with non-zero Layer are selected.
    # items[i] - numeric serial. Hex is used for output only. The loop does not access the last
    # index.

    # ID="self" - current character, his direct items with non-zero Layer are selected.
    VAR items = UO.GetEquipment('self')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- ID="self" - current character, his direct items with non-zero Layer are selected.
- items[i] - numeric serial. Hex is used for output only. The loop does not access the last index.

### Check first entry before reading

```vb
# Check first entry before reading
#
# Reads the list of equipment on non-zero object layers.
#
# Array<Integer> - serial of each item whose Container is equal to ID and Layer is not equal to
# Invalid. For ground/0, an empty Array is returned. Without entries, an empty Array is
# returned. The list contains ID, not type and no layers.

SUB Main()
    # ID="self" - current character, his direct items with non-zero Layer are selected.
    # Two different things are checked: the record in the snapshot and the existence of the object
    # now. Order without explicit sorting does not mean closeness.

    # ID="self" - current character, his direct items with non-zero Layer are selected.
    VAR items = UO.GetEquipment('self')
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

- ID="self" - current character, his direct items with non-zero Layer are selected.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

---

[ru](API-UO-GetEquipment) · [en](API-UO-GetEquipment-en) · [uk](API-UO-GetEquipment-uk) · [de](API-UO-GetEquipment-de) · [fr](API-UO-GetEquipment-fr) · [it](API-UO-GetEquipment-it) · [es](API-UO-GetEquipment-es) · [zh-tw](API-UO-GetEquipment-zh-tw) · [ja](API-UO-GetEquipment-ja) · [ko](API-UO-GetEquipment-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
