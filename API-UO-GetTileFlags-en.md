# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the graphic property bitmask from the tiledata entry.

## Exact syntax

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Parameters

- `group` — 0 - land table (land); 1 - table of static graphic. The implementation considers any nonzero group to be a second table; use 0 or 1.
- `tileId` — Graphic/type records in tiledata, usually the integer 0…65535. This is not the serial of an object or an index of statics inside a cell.

## Returns

Integer — low-order 32 bits of tiledata flags. The most significant bit set results in a negative sign number. 0 means the absence of these flags or invalid tileId; This is not an independent sign of an error and not Boolean. Multiple properties can be set at the same time.

## Behavior

- This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, and not from the current state of a particular item.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetTileFlags

Reads the graphic property bitmask from the tiledata entry. At this stage `GetTileFlags` are called. This command reads the graphic reference entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same. The property is read from the graphic data, and not from the current state of a particular item.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetTileFlags`.

#### 2. GetTileFlags

The `GetTileFlags` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTileFlags`.

Result of the external command: Integer - low-order 32 bits of flags tiledata. The most significant bit set results in a negative sign number. 0 means the absence of these flags or invalid tileId; This is not an independent sign of an error and not Boolean. Multiple properties can be set at the same time.


## Examples

### Read the property of the famous static graphic

```vb
# Read the property of the famous static graphic
#
# Reads the graphic property bitmask from the tiledata entry.
#
# Integer — low-order 32 bits of tiledata flags. The most significant bit set results in a
# negative sign number. 0 means the absence of these flags or invalid tileId; This is not an
# independent sign of an error and not Boolean. Multiple properties can be set at the same time.

SUB Main()
    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    # value contains the result described in the Returns section; its meaning does not coincide with
    # serial.

    # group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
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
# Reads the graphic property bitmask from the tiledata entry.
#
# Integer — low-order 32 bits of tiledata flags. The most significant bit set results in a
# negative sign number. 0 means the absence of these flags or invalid tileId; This is not an
# independent sign of an error and not Boolean. Multiple properties can be set at the same time.

SUB Main()
    # FindType returns serial. GetType turns it into numeric graphic.
    # group=1 is used for items; in tileId graphic is transmitted, not item.

    # FindType returns serial. GetType turns it into numeric graphic.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# Reads the graphic property bitmask from the tiledata entry.
#
# Integer — low-order 32 bits of tiledata flags. The most significant bit set results in a
# negative sign number. 0 means the absence of these flags or invalid tileId; This is not an
# independent sign of an error and not Boolean. Multiple properties can be set at the same time.

SUB Main()
    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current
    # map.
    # land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight
    # the ground gives 0.

    # The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains graphic lands. group=0 chooses land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
