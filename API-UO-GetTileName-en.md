# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the name graphic from the entry tiledata.

## Exact syntax

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Parameters

- `group` — 0 - land table (land); 1 - table of static graphic. The implementation considers any nonzero group to be a second table; use 0 or 1.
- `tileId` — Graphic/type records in tiledata, usually the integer 0…65535. This is not the serial of an object or an index of statics inside a cell.

## Returns

String - name from game files tiledata. An empty string means an empty name or an invalid tileId. The name is taken from the game resources and is not automatically translated into the IDE interface language. This is not the name of a specific item from the server.

## Behavior

- This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, and not from the current state of a particular item.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetTileName

Reads the name graphic from the entry tiledata. At this stage `GetTileDataName` are called. This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same. The property is read from the graphic data, and not from the current state of a particular item.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetTileName`.

#### 2. GetTileDataName

The `GetTileDataName` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTileDataName`.

Result of the external command: String - name from the game files tiledata. An empty string means an empty name or an invalid tileId. The name is taken from the game resources and is not automatically translated into the IDE interface language. This is not the name of a specific item from the server.


## Examples

### Read the property of the famous static graphic

```vb
# Read the property of the famous static graphic
#
# Reads the name graphic from the entry tiledata.
#
# String - name from game files tiledata. An empty string means an empty name or an invalid
# tileId. The name is taken from the game resources and is not automatically translated into the
# IDE interface language. This is not the name of a specific item from the server.

SUB Main()
    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    # value contains the result described in the Returns section; its meaning does not coincide with
    # serial.

    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
    END IF
END SUB
```

**Parameter and execution notes:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

### Read the graphic property of the found item

```vb
# Read the graphic property of the found item
#
# Reads the name graphic from the entry tiledata.
#
# String - name from game files tiledata. An empty string means an empty name or an invalid
# tileId. The name is taken from the game resources and is not automatically translated into the
# IDE interface language. This is not the name of a specific item from the server.

SUB Main()
    # FindType returns serial. GetType turns it into numeric graphic.
    # group=1 is used for items; in tileId graphic is transmitted, not item.

    # FindType returns serial. GetType turns it into numeric graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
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
# Reads the name graphic from the entry tiledata.
#
# String - name from game files tiledata. An empty string means an empty name or an invalid
# tileId. The name is taken from the game resources and is not automatically translated into the
# IDE interface language. This is not the name of a specific item from the server.

SUB Main()
    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current
    # map.
    # land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight
    # the ground gives 0.

    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
