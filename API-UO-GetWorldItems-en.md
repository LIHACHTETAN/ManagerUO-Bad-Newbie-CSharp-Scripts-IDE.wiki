# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns an array ID of world items or the selected container.

## Exact syntax

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Parameters

- `type` — The first argument of the filtered form: graphic/type, -1 or 0xFFFF - any. This is not serial. Without all arguments, a separate form without filtering is used.
- `color` — Hue; default -1, any color. 0xFFFF also accepts any hue.
- `distance` — Radius in cells according to X/Y. A negative value or absence use FindDistance; 0 means the same cell. For a container, the distance to the container is checked, not its internal X/Y.
- `container` — The default is earth. ground, numeric 0/1 and their strings - ground. backpack, my and numeric -1 are the direct contents of the backpack. Serial/hex-string/alias of the container - its direct contents; self selects items whose parent is a character. An unknown name and a missing backpack give an empty array, not land.
- `nearest` — Default is FALSE. TRUE sorts by distance, then by numeric serial. For one container, the distance for all results is the same.
- `maxZ` — Permissible height difference relative to self. A negative value or absence use FindVertical; 0 requires the same height. In a container, the height of the container itself is taken.

## Returns

Array<Integer> - serial/ID items, not type, coordinates or Amount. Empty Array with no matches. GetWorldItems() returns all loaded items outside of containers without Ignore/range/height; GetWorldItems(type,...) uses the listed filters and Ignore. NPC/players are not included in any form.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The FindItem/FindCount/GetFoundItems image does not change. The team does not open the container or go through the enclosed bags.
- To disable restrictions, -1 is not enough: it is a choice of the current setting, not an infinite radius. Specify the desired non-negative distance/maxZ or use the no-argument form for all loaded land items.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns an array ID of world items or the selected container.

Registered forms:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.

Tested fragment C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Array is an array with indexes from 0. Save it in VAR, check GetArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.

Tested fragment C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCompactSearchApi`.

#### 3. GetWorldItems

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The FindItem/FindCount/GetFoundItems image does not change. The team does not open the container or go through the enclosed bags.

Tested fragment C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWorldItems`.

#### 4. GetFindVertical

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

To disable restrictions, -1 is not enough: it is a choice of the current setting, not an infinite radius. Specify the desired non-negative distance/maxZ or use the no-argument form for all loaded land items.

Tested fragment C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetFindVertical`.

Array<Integer> - serial/ID items, not type, coordinates or Amount. Empty Array with no matches. GetWorldItems() returns all loaded items outside of containers without Ignore/range/height; GetWorldItems(type,...) uses the listed filters and Ignore. NPC/players are not included in any form.


## Examples

### Count all loaded land items

```vb
# Count all loaded land items
#
# Returns an array ID of world items or the selected container.
#
# Array<Integer> - serial/ID items, not type, coordinates or Amount. Empty Array without
# coincidences. GetWorldItems() returns all loaded items outside of containers without
# Ignore/range/altitude; GetWorldItems(type,...) uses the listed filters and Ignore.
# NPC/players are not included in any form.

SUB Main()
    # No parameters: special form without filters.
    # The result does not mean all map or server items. Ignore does not apply here.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- No parameters: special form without filters.
- The result does not mean all map or server items. Ignore does not apply here.

### Find the nearest stack of the desired type and color

```vb
# Find the nearest stack of the desired type and color
#
# Returns an array ID of world items or the selected container.
#
# Array<Integer> - serial/ID items, not type, coordinates or Amount. Empty Array without
# coincidences. GetWorldItems() returns all loaded items outside of containers without
# Ignore/range/altitude; GetWorldItems(type,...) uses the listed filters and Ignore.
# NPC/players are not included in any form.

SUB Main()
    # type=0x0EED - gold, color=-1 - any; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # The first entry is the closest matching non-ignorable item; distance doesn't check walls or
    # availability of transfer.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- type=0x0EED - gold, color=-1 - any; distance=5, container=ground, nearest=TRUE, maxZ=3.
- The first entry is the closest matching non-ignorable item; distance does not check walls or carry accessibility.

### Calculate the direct contents of the backpack

```vb
# Calculate the direct contents of the backpack
#
# Returns an array ID of world items or the selected container.
#
# Array<Integer> - serial/ID items, not type, coordinates or Amount. Empty Array without
# coincidences. GetWorldItems() returns all loaded items outside of containers without
# Ignore/range/altitude; GetWorldItems(type,...) uses the listed filters and Ignore.
# NPC/players are not included in any form.

SUB Main()
    # Any type/color; my chooses a backpack. The distance 20 and the difference Z 255 refer to the container.
    # FALSE preserves the original order.
    # The straight lines items are counted, not the ones in the stacks or the contents of the nested bags. Without a backpack
    # returns empty Array.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- Any type/color; my chooses a backpack. The distance 20 and the difference Z 255 refer to the container. FALSE maintains the original order.
- The straight lines items are counted, not the ones in the stacks or the contents of the nested bags. Without the backpack, the empty Array is returned.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
