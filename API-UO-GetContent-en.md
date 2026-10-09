# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the direct contents of a container or loaded items on the ground.

## Exact syntax

```text
UO.GetContent(ID:Any) -> Any
```

## Parameters

- `ID` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type. The lines my/backpack select the backpack. Only explicit 0, "0" or "ground" select land. An unknown alias, a missing backpack, a negative ID, or an inappropriate value type results in an empty array.

## Returns

Array<Integer> - serial of each direct child item. For ground/0 - items outside containers; Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty Array is returned. The list contains ID, not type, and no layers.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- There is no recursive traversal of nested bags, sorting by distance, or Ignore or FindDistance/FindVertical filter. The snapshot of the regular FindType does not change.
- An unopened chest may appear empty: the absence of received data does not prove the server is empty. First use open container and wait for its contents.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the direct contents of a container or loaded items on the ground. At this stage, `GetEquipment`, `GetContent` are called. Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server. Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action. There is no recursive traversal of nested bags, sorting by distance, or Ignore or FindDistance/FindVertical filter. The photo of the regular FindType does not change. An unopened chest may appear empty: the absence of received data does not prove the server is empty. First use open container and wait for its contents.

```csharp
case "getcontent":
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

The result of the external command is: Array<Integer> - serial of each direct child. For ground/0 - items outside containers; Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty Array is returned. The list contains ID, not type, and no layers.


## Examples

### Get list size

```vb
# Get list size
#
# Reads the direct contents of a container or loaded items on the ground.
#
# Array<Integer> - serial of each direct child item. For ground/0 - items outside containers;
# Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty
# Array is returned. The list contains ID, not type, and no layers.

SUB Main()
    # ID="backpack" - current character's backpack, direct nested items only.
    # Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives
    # 0.

    # ID="backpack" - current character's backpack, direct nested items only.
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- ID="backpack" - current character's backpack, direct nested items only.
- Length - number of records/ID. This is not the sum of Amount in stacks. The empty list gives 0.

### Bypass all found ID

```vb
# Bypass all found ID
#
# Reads the direct contents of a container or loaded items on the ground.
#
# Array<Integer> - serial of each direct child item. For ground/0 - items outside containers;
# Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty
# Array is returned. The list contains ID, not type, and no layers.

SUB Main()
    # ID="backpack" - current character's backpack, direct nested items only.
    # items[i] - numeric serial. Hex is used for output only. The loop does not access the last
    # index.

    # ID="backpack" - current character's backpack, direct nested items only.
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- ID="backpack" - current character's backpack, direct nested items only.
- items[i] - numeric serial. Hex is used for output only. The loop does not access the last index.

### Check first entry before reading

```vb
# Check first entry before reading
#
# Reads the direct contents of a container or loaded items on the ground.
#
# Array<Integer> - serial of each direct child item. For ground/0 - items outside containers;
# Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty
# Array is returned. The list contains ID, not type, and no layers.

SUB Main()
    # ID="backpack" - current character's backpack, direct nested items only.
    # Two different things are checked: the record in the snapshot and the existence of the object
    # now. Order without explicit sorting does not mean closeness.

    # ID="backpack" - current character's backpack, direct nested items only.
    VAR items = UO.GetContent('backpack')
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

- ID="backpack" - current character's backpack, direct nested items only.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

### Get all downloaded land items

```vb
# Get all downloaded land items
#
# Reads the direct contents of a container or loaded items on the ground.
#
# Array<Integer> - serial of each direct child item. For ground/0 - items outside containers;
# Both usual ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty
# Array is returned. The list contains ID, not type, and no layers.

SUB Main()
    # ID="ground" clearly selects land. NPC/players are not included in this list.
    # The search radius here is not limited to FindDistance. For filter type and distance there is
    # GetWorldItems(type,color,distance).

    # ID="ground" clearly selects land. NPC/players are not included in this list.
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**Parameter and execution notes:**

- ID="ground" clearly selects land. NPC/players are not included in this list.
- The search radius here is not limited to FindDistance. For filter type and distance there is GetWorldItems(type,color,distance).

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
