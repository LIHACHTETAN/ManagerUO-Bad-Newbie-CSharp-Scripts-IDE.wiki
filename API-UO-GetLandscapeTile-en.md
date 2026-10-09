# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the land of one cell of the current card.

## Exact syntax

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Parameters

- `x` — X cells of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cells of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.

## Returns

Array from three Integer: `[0] graphic` - type lands; `[1] z` - world altitude of the earth; `[2] flags` — low-order 32 bits of tiledata flags. If the card/tile is not available or there is no land, an empty array `[]` is returned. This is a flat record, not a list of three tiles.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetLandscapeTile

Reads the land of one cell of the current card. At this stage `GetLandscapeTile` are called. The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message. Array indices start with 0. Please check GetArrayLength before reading the field. Z means height in the world; layer is the property of the equipment from tiledata, and index is the serial number of the cell entry.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetLandscapeTile`.

#### 2. GetLandscapeTile

The `GetLandscapeTile` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLandscapeTile`.

Result of the external team: Array out of three Integer: `[0] graphic` - type lands; `[1] z` - world altitude of the earth; `[2] flags` — low-order 32 bits of tiledata flags. If the card/tile is not available or there is no land, an empty array `[]` is returned. This is a flat record, not a list of three tiles.


## Examples

### Show the ground under the character

```vb
# Show the ground under the character
#
# Reads the land of one cell of the current card.
#
# Array from three Integer: `[0] graphic` - type lands; `[1] z` - world altitude of the earth;
# `[2] flags` — low-order 32 bits of tiledata flags. If the card/tile is not available or there
# is no land, an empty array `[]` is returned. This is a flat record, not a list of three tiles.

SUB Main()
    # x/y are taken from the character's position; map=WorldNum() selects the current card.
    # The presence of three fields is checked before indexing; land[0] - graphic, land[1] - Z.

    # x/y are taken from the character's position; map=WorldNum() selects the current card.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- x/y are taken from the character's position; map=WorldNum() selects the current card.
- The presence of three fields is checked before indexing; land[0] - graphic, land[1] - Z.

### Compare the height of an adjacent cell

```vb
# Compare the height of an adjacent cell
#
# Reads the land of one cell of the current card.
#
# Array from three Integer: `[0] graphic` - type lands; `[1] z` - world altitude of the earth;
# `[2] flags` — low-order 32 bits of tiledata flags. If the card/tile is not available or there
# is no land, an empty array `[]` is returned. This is a flat record, not a list of three tiles.

SUB Main()
    # x+1 is a neighboring cell, y and map are preserved.
    # deltaZ compares the land and the character. This is not a passability test: bridges and
    # statics are counted separately.

    # x+1 is a neighboring cell, y and map are preserved.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Parameter and execution notes:**

- x+1 is a neighboring cell, y and map are preserved.
- deltaZ compares the land and the character. This is not a passability test: bridges and statics are counted separately.

### Read the name of the found land

```vb
# Read the name of the found land
#
# Reads the land of one cell of the current card.
#
# Array from three Integer: `[0] graphic` - type lands; `[1] z` - world altitude of the earth;
# `[2] flags` — low-order 32 bits of tiledata flags. If the card/tile is not available or there
# is no land, an empty array `[]` is returned. This is a flat record, not a list of three tiles.

SUB Main()
    # group=0 selects land; land[0] - graphic.
    # GetTileName returns text, whereas GetLandscapeTile returns an array.

    # group=0 selects land; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Parameter and execution notes:**

- group=0 selects land; land[0] - graphic.
- GetTileName returns text, whereas GetLandscapeTile returns an array.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
