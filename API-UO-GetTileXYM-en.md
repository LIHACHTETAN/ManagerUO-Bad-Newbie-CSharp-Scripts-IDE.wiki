# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads matching graphic IDs from the object chain of a cell on the currently loaded game map.

## Exact syntax

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Parameters

- `x` — Coordinate X of the cell, Integer.
- `y` — Coordinate Y of the cell, Integer.
- `map` — Card number; must match World.MapIndex, and World.Map must exist.
- `tileStart` — Lower enabled limit Graphic.
- `tileEnd` — Upper included limit Graphic. The reverse range is not rearranged and does not produce matches.
- `uoPath` — The compatibility setting converts to String, but the current bridge does not use it and does not load the other UO file folder.

## Returns

Array of Integers in flat groups of four: [graphic,x,y,z,graphic,x,y,z,...]. An unavailable or different map gives an empty array and a diagnostic message; no matching graphics also gives an empty array.

## Behavior

- Goes along World.Map.GetTile(x,y).TNext and checks tileStart<=Graphic<=tileEnd. Object types are not filtered separately: this is a chain of cells, not just statics.
- Reads client-side loaded geometry. It does not load another map/facet or use uoPath to load UO files. The record count is array length divided by 4.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetTileXYM

Reads matching graphic IDs from the object chain of a cell on the currently loaded game map. Goes along World.Map.GetTile(x,y).TNext and checks tileStart<=Graphic<=tileEnd. Object types are not filtered separately: this is a chain of cells, not just statics. Reads client-side loaded geometry. It does not load another map/facet or use uoPath to load UO files. The record count is array length divided by 4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetTileXYM`.

#### 2. GetTileXYM

The `GetTileXYM` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTileXYM`.

Result of the external command: Array Integer with flat fours [graphic,x,y,z,graphic,x,y,z,...]. The map error gives an empty array and a message; no matches also results in an empty array.


## Examples

### All graphs of the current cell

```vb
# All graphs of the current cell
#
# Reads matching graphic IDs from the object chain of a cell on the currently loaded game map.
#
# Array of Integers in flat groups of four: [graphic,x,y,z,graphic,x,y,z,...]. An unavailable or
# different map gives an empty array and a diagnostic message; no matching graphics also gives
# an empty array.

SUB Main()
    # Each entry takes four Integer.

    # Each entry takes four Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Parameter and execution notes:**

- Each entry takes four Integer.

### Print graphic and height

```vb
# Print graphic and height
#
# Reads matching graphic IDs from the object chain of a cell on the currently loaded game map.
#
# Array of Integers in flat groups of four: [graphic,x,y,z,graphic,x,y,z,...]. An unavailable or
# different map gives an empty array and a diagnostic message; no matching graphics also gives
# an empty array.

SUB Main()
    # The indexes i and i+3 correspond to graphic and z of one record.

    # The indexes i and i+3 correspond to graphic and z of one record.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Parameter and execution notes:**

- The indexes i and i+3 correspond to graphic and z of one record.

### Reverse Range

```vb
# Reverse Range
#
# Reads matching graphic IDs from the object chain of a cell on the currently loaded game map.
#
# Array of Integers in flat groups of four: [graphic,x,y,z,graphic,x,y,z,...]. An unavailable or
# different map gives an empty array and a diagnostic message; no matching graphics also gives
# an empty array.

SUB Main()
    # The range 100..99 does not contain any graphic and produces an empty array.

    # The range 100..99 does not contain any graphic and produces an empty array.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Parameter and execution notes:**

- The range 100..99 does not contain any graphic and produces an empty array.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
