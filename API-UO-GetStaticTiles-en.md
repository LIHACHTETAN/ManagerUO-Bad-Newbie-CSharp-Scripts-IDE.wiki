# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads entries above the ground in one cell of the current map.

## Exact syntax

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Parameters

- `x` — X cells of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cells of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.

## Returns

Array is a flat sequence of Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The number of entries is equal to the length of the array / 3. For the entry i, graphic is in `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an inaccessible card/cell. Serial and layer number are not returned here.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.
- The current bridge lists Static, Multi and world Item in the cell chain. The name of the command does not limit the result solely to statics.mul records. The chain order does not guarantee sorting by Z.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetStaticTiles

Reads entries above the ground in one cell of the current map. At this stage `GetStaticTiles` are called. The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message. Array indices start with 0. Please check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry. The current bridge lists Static, Multi and world Item in the cell chain. The name of the command does not limit the result solely to statics.mul records. The chain order does not guarantee sorting by Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetStaticTiles`.

#### 2. GetStaticTiles

The `GetStaticTiles` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetStaticTiles`.

The result of the external command: Array is a flat sequence of Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The number of entries is equal to the length of the array / 3. For the entry i, graphic is in `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an inaccessible card/cell. Serial and layer number are not returned here.


## Examples

### Count cell entries

```vb
# Count cell entries
#
# Reads entries above the ground in one cell of the current map.
#
# Array is a flat sequence of Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The
# number of entries is equal to the length of the array / 3. For the entry i, graphic is in
# `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an
# inaccessible card/cell. Serial and layer number are not returned here.

SUB Main()
    # x/y/map select the current cell.
    # The length of the array is the number of fields. Dividing by 3 gives the number of records.

    # x/y/map select the current cell.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Parameter and execution notes:**

- x/y/map select the current cell.
- The length of the array is the number of fields. Dividing by 3 gives the number of records.

### Iterate over graphic and the height of all records

```vb
# Iterate over graphic and the height of all records
#
# Reads entries above the ground in one cell of the current map.
#
# Array is a flat sequence of Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The
# number of entries is equal to the length of the array / 3. For the entry i, graphic is in
# `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an
# inaccessible card/cell. Serial and layer number are not returned here.

SUB Main()
    # offset is the index of the first field of the next triple, increasing by 3.
    # The offset+2 check protects the read of the entire record.

    # offset is the index of the first field of the next triple, increasing by 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Parameter and execution notes:**

- offset is the index of the first field of the next triple, increasing by 3.
- The offset+2 check protects the read of the entire record.

### Read hue first entry

```vb
# Read hue first entry
#
# Reads entries above the ground in one cell of the current map.
#
# Array is a flat sequence of Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The
# number of entries is equal to the length of the array / 3. For the entry i, graphic is in
# `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an
# inaccessible card/cell. Serial and layer number are not returned here.

SUB Main()
    # x+1 selects an adjacent cell.
    # tiles[2] — color of the first record; This is not the third tile.

    # x+1 selects an adjacent cell.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Parameter and execution notes:**

- x+1 selects an adjacent cell.
- tiles[2] — color of the first record; This is not the third tile.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
