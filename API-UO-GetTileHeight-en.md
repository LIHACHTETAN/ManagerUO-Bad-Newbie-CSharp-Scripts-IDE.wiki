# UO.GetTileHeight

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the height of graphic from the entry tiledata.

## Exact syntax

```text
UO.GetTileHeight(group:Any, tileId:Any) -> Integer
```

## Parameters

- `group` — 0 - land table (land); 1 - table of static graphic. The implementation considers any nonzero group to be a second table; use 0 or 1.
- `tileId` — Graphic/type records in tiledata, usually the integer 0…65535. This is not the serial of an object or an index of statics inside a cell.

## Returns

Integer - graphic height in Z units from tiledata. This is the height size of the graphic, not the world coordinate of its base Z. For ground, missing entry, or zero altitude, 0 is returned. Height in itself does not prove cross-country ability.

## Behavior

- This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, and not from the current state of a particular item.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetTileHeight

Reads the height of graphic from the entry tiledata. At this stage `GetTileDataProperties` are called. This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same. The property is read from the graphic data, and not from the current state of a particular item.

```csharp
public int GetTileHeight(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetTileHeight`.

#### 2. GetTileDataProperties

The `GetTileDataProperties` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTileDataProperties`.

Result of the external command: Integer - graphic height in Z units from tiledata. This is the height size of the graphic, not the world coordinate of its base Z. For ground, missing entry, or zero altitude, 0 is returned. Height in itself does not prove cross-country ability.


## Examples

### Read the property of the famous static graphic

```vb
# Read the property of the famous static graphic
#
# Reads the height of graphic from the entry tiledata.
#
# Integer - graphic height in Z units from tiledata. This is the height size of the graphic, not
# the world coordinate of its base Z. For ground, missing entry, or zero altitude, 0 is
# returned. Height in itself does not prove cross-country ability.

SUB Main()
    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    # value contains the result described in the Returns section; its meaning does not coincide with
    # serial.

    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    VAR value = UO.GetTileHeight(1, 0x0CCA)
    UO.Print('Tiledata height: ' + CStr(value))
END SUB
```

**Parameter and execution notes:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

### Read the graphic property of the found item

```vb
# Read the graphic property of the found item
#
# Reads the height of graphic from the entry tiledata.
#
# Integer - graphic height in Z units from tiledata. This is the height size of the graphic, not
# the world coordinate of its base Z. For ground, missing entry, or zero altitude, 0 is
# returned. Height in itself does not prove cross-country ability.

SUB Main()
    # FindType returns serial. GetType turns it into numeric graphic.
    # group=1 is used for items; in tileId graphic is transmitted, not item.

    # FindType returns serial. GetType turns it into numeric graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileHeight(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType returns serial. GetType turns it into numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

### Read the property of the land under the character

```vb
# Read the property of the land under the character
#
# Reads the height of graphic from the entry tiledata.
#
# Integer - graphic height in Z units from tiledata. This is the height size of the graphic, not
# the world coordinate of its base Z. For ground, missing entry, or zero altitude, 0 is
# returned. Height in itself does not prove cross-country ability.

SUB Main()
    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current
    # map.
    # land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight
    # the ground gives 0.

    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileHeight(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

---

[ru](API-UO-GetTileHeight) · [en](API-UO-GetTileHeight-en) · [uk](API-UO-GetTileHeight-uk) · [de](API-UO-GetTileHeight-de) · [fr](API-UO-GetTileHeight-fr) · [it](API-UO-GetTileHeight-it) · [es](API-UO-GetTileHeight-es) · [zh-tw](API-UO-GetTileHeight-zh-tw) · [ja](API-UO-GetTileHeight-ja) · [ko](API-UO-GetTileHeight-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
