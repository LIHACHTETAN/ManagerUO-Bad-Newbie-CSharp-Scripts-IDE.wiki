# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns an extended record of a single record above the ground of the selected cell.

## Exact syntax

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## Parameters

- `x` — X cells of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cells of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.
- `index` — The serial number of the record in the results is GetStaticTiles, starting with 0. This is not graphic, not Z, and not a layer of equipment. In the form of 3 arguments, index comes third; in the form of 4 arguments map third, index fourth.

## Returns

Array from 11 fields of one record; indices start with 0:

- `[0] kind` - String: "land", "static" or "object".
- `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
- `[2] graphic` - Integer: type graphics.
- `[3] x`, `[4] y` - Integer: world coordinates of the cell.
- `[5] z` - Integer: world base height.
- `[6] hue` - Integer: color, near the ground 0.
- `[7] flags` - Integer: low-order 32 flag bits tiledata.
- `[8] name` - String: name from tiledata.
- `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - Integer: height of graphic from tiledata, near the ground 0; not the coordinate Z.

An empty `[]` array means no entry or an inaccessible card/cell. For GetStaticTileAt, negative/too large index also gives `[]`; Index overflow does not select someone else's entry.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetStaticTileAt

Returns an extended record of a single record above the ground of the selected cell. The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message. Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetStaticTileAt`.

#### 2. GetStaticTileAt

The `GetStaticTileAt` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetStaticTiles` are called.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetStaticTileAt`.

#### 3. GetStaticTiles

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

Result of the external command: Array from 11 fields of one record; indices start with 0:

- `[0] kind` - String: "land", "static" or "object".
- `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
- `[2] graphic` - Integer: type graphics.
- `[3] x`, `[4] y` - Integer: world coordinates of the cell.
- `[5] z` - Integer: world base height.
- `[6] hue` - Integer: color, near the ground 0.
- `[7] flags` - Integer: low-order 32 flag bits tiledata.
- `[8] name` - String: name from tiledata.
- `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - Integer: height of graphic from tiledata, near the ground 0; not the coordinate Z.

An empty `[]` array means no entry or an inaccessible card/cell. For GetStaticTileAt, negative/too large index also gives `[]`; index overflow does not select someone else's entry.


## Examples

### Read type, Z and layer separately

```vb
# Read type, Z and layer separately
#
# Returns an extended record of a single record above the ground of the selected cell.
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: world base height.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 flag bits tiledata.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static
# index.
# - `[10] height` - Integer: height of graphic from tiledata, near the ground 0; not the
# coordinate Z.
#
# An empty `[]` array means no entry or an inaccessible card/cell. For GetStaticTileAt,
# negative/too large index also gives `[]`; Index overflow does not select someone else's entry.

SUB Main()
    # x/y — character position; the card is lowered and selected automatically. For GetStaticTileAt,
    # index=0 means the first entry.
    # The fields [2], [5], [9] have different meanings; all are read only after checking the length
    # of 11.

    # x/y — character position; the card is lowered and selected automatically. For GetStaticTileAt, index=0 means the first entry.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- x/y — character position; the card is lowered and selected automatically. For GetStaticTileAt, index=0 means the first entry.
- The fields [2], [5], [9] have different meanings; all are read only after checking the length of 11.

### Get name and height graphic

```vb
# Get name and height graphic
#
# Returns an extended record of a single record above the ground of the selected cell.
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: world base height.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 flag bits tiledata.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static
# index.
# - `[10] height` - Integer: height of graphic from tiledata, near the ground 0; not the
# coordinate Z.
#
# An empty `[]` array means no entry or an inaccessible card/cell. For GetStaticTileAt,
# negative/too large index also gives `[]`; Index overflow does not select someone else's entry.

SUB Main()
    # The same coordinates are used; GetStaticTileAt reads index=0.
    # tile[8] is the name string, tile[10] is the height dimension from tiledata, not Z base.

    # The same coordinates are used; GetStaticTileAt reads index=0.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Parameter and execution notes:**

- The same coordinates are used; GetStaticTileAt reads index=0.
- tile[8] is the name string, tile[10] is the height dimension from tiledata, not Z base.

### Prepare target using type and coordinates

```vb
# Prepare target using type and coordinates
#
# Returns an extended record of a single record above the ground of the selected cell.
#
# Array from 11 fields of one record; indices start with 0:
#
# - `[0] kind` - String: "land", "static" or "object".
# - `[1] serial` - Integer: serial dynamic item; for land/static is equal to 0.
# - `[2] graphic` - Integer: type graphics.
# - `[3] x`, `[4] y` - Integer: world coordinates of the cell.
# - `[5] z` - Integer: world base height.
# - `[6] hue` - Integer: color, near the ground 0.
# - `[7] flags` - Integer: low-order 32 flag bits tiledata.
# - `[8] name` - String: name from tiledata.
# - `[9] layer` - Integer: a layer of equipment from tiledata, near the ground 0; not a static
# index.
# - `[10] height` - Integer: height of graphic from tiledata, near the ground 0; not the
# coordinate Z.
#
# An empty `[]` array means no entry or an inaccessible card/cell. For GetStaticTileAt,
# negative/too large index also gives `[]`; Index overflow does not select someone else's entry.

SUB Main()
    # WaitTargetTile receives graphic, x, y, z from fields 2…5.
    # This is just preparation for the next target. The example does not trigger a tool or spell.
    # serial=0 for statics should not be passed as ID of the item.

    # WaitTargetTile receives graphic, x, y, z from fields 2…5.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Parameter and execution notes:**

- WaitTargetTile receives graphic, x, y, z from fields 2…5.
- This is just preparation for the next target. The example does not trigger a tool or spell. serial=0 for statics should not be passed as ID of the item.

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
