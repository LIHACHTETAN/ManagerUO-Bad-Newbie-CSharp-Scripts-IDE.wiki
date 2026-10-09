# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the extended help entry static graphic from tiledata.

## Exact syntax

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## Parameters

- `Tile` — Graphic/type records, not serial and not an index inside the cell. The static table is selected by the command name itself.

## Returns

Array from 17 fields for valid graphic. All fields Integer, except name (String):

- `[0] graphic` - graphic/type records.
- `[1] flags` — low-order 32 flag bits.
- `[2] name` - name from tiledata (String).
- `[3] weight` - weight from tiledata.
- `[4] layer` — equipment layer number.
- `[5] count` is the Count field from tiledata, not the number of items in the world.
- `[6] animId` - ID animations.
- `[7] hue` - hue from tiledata.
- `[8] lightIndex` — light source index.
- `[9] height` - height graphic, not world height Z.
- `[10] wet` - 1 if wet is installed, otherwise 0.
- `[11] impassable` - 1 if impassable, otherwise 0.
- `[12] surface` - 1 if surface, otherwise 0.
- `[13] foliage` - 1 if foliage, otherwise 0.
- `[14] door` - 1 if door, otherwise 0.
- `[15] wall` - 1 if wall, otherwise 0.
- `[16] container` - 1 if container, otherwise 0.

For an invalid graphic, there are no reference properties: the short array `[переданный graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not Pascal record or a list of objects.

## Behavior

- The command reads tiledata and does not require an item with this graphic in the world. Flags describe the resource; the result does not replace a full route check.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the extended help entry static graphic from tiledata. The command reads tiledata and does not require an item with this graphic in the world. Flags describe the resource; the result does not replace a full route check.

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

The `BuildTileData` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildTileData`.

#### 3. BuildTileData

The `BuildTileData` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildTileData`.

#### 4. BuildTileData

The `BuildTileData` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties` are called.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildTileData`.

#### 5. GetTileFlags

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

#### 6. GetTileDataName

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

#### 7. GetTileDataProperties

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

Result of external command: Array from 17 fields for valid graphic. All fields Integer, except name (String):

- `[0] graphic` - graphic/type records.
- `[1] flags` — low-order 32 flag bits.
- `[2] name` - name from tiledata (String).
- `[3] weight` - weight from tiledata.
- `[4] layer` — equipment layer number.
- `[5] count` is the Count field from tiledata, not the number of items in the world.
- `[6] animId` - ID animations.
- `[7] hue` - hue from tiledata.
- `[8] lightIndex` — light source index.
- `[9] height` - height graphic, not world height Z.
- `[10] wet` - 1 if wet is installed, otherwise 0.
- `[11] impassable` - 1 if impassable, otherwise 0.
- `[12] surface` - 1 if surface, otherwise 0.
- `[13] foliage` - 1 if foliage, otherwise 0.
- `[14] door` - 1 if door, otherwise 0.
- `[15] wall` - 1 if wall, otherwise 0.
- `[16] container` - 1 if container, otherwise 0.

For an invalid graphic, there are no reference properties: the short array `[переданный graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not Pascal record or a list of objects.


## Examples

### Read entry name

```vb
# Read entry name
#
# Reads the extended help entry static graphic from tiledata.
#
# Array from 17 fields for valid graphic. All fields Integer, except name (String):
#
# - `[0] graphic` - graphic/type records.
# - `[1] flags` — low-order 32 flag bits.
# - `[2] name` - name from tiledata (String).
# - `[3] weight` - weight from tiledata.
# - `[4] layer` — equipment layer number.
# - `[5] count` is the Count field from tiledata, not the number of items in the world.
# - `[6] animId` - ID animations.
# - `[7] hue` - hue from tiledata.
# - `[8] lightIndex` — light source index.
# - `[9] height` - height graphic, not world height Z.
# - `[10] wet` - 1 if wet is installed, otherwise 0.
# - `[11] impassable` - 1 if impassable, otherwise 0.
# - `[12] surface` - 1 if surface, otherwise 0.
# - `[13] foliage` - 1 if foliage, otherwise 0.
# - `[14] door` - 1 if door, otherwise 0.
# - `[15] wall` - 1 if wall, otherwise 0.
# - `[16] container` - 1 if container, otherwise 0.
#
# For an invalid graphic, there are no reference properties: the short array `[переданный
# graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not
# Pascal record or a list of objects.

SUB Main()
    # Tile — numeric graphic of the selected table.
    # data[2] contains the name. Length checking separates a full entry from a short entry of an
    # invalid graphic.

    # Tile — numeric graphic of the selected table.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- Tile — numeric graphic of the selected table.
- data[2] contains the name. Length checking separates a full entry from a short entry of an invalid graphic.

### Check individual boolean flag

```vb
# Check individual boolean flag
#
# Reads the extended help entry static graphic from tiledata.
#
# Array from 17 fields for valid graphic. All fields Integer, except name (String):
#
# - `[0] graphic` - graphic/type records.
# - `[1] flags` — low-order 32 flag bits.
# - `[2] name` - name from tiledata (String).
# - `[3] weight` - weight from tiledata.
# - `[4] layer` — equipment layer number.
# - `[5] count` is the Count field from tiledata, not the number of items in the world.
# - `[6] animId` - ID animations.
# - `[7] hue` - hue from tiledata.
# - `[8] lightIndex` — light source index.
# - `[9] height` - height graphic, not world height Z.
# - `[10] wet` - 1 if wet is installed, otherwise 0.
# - `[11] impassable` - 1 if impassable, otherwise 0.
# - `[12] surface` - 1 if surface, otherwise 0.
# - `[13] foliage` - 1 if foliage, otherwise 0.
# - `[14] door` - 1 if door, otherwise 0.
# - `[15] wall` - 1 if wall, otherwise 0.
# - `[16] container` - 1 if container, otherwise 0.
#
# For an invalid graphic, there are no reference properties: the short array `[переданный
# graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not
# Pascal record or a list of objects.

SUB Main()
    # data[11] - separate field impassable: 1=true, 0=false.
    # This check does not take into account other objects in the cell or the character's abilities.

    # data[11] - separate field impassable: 1=true, 0=false.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- data[11] - separate field impassable: 1=true, 0=false.
- This check does not take into account other objects in the cell or the character's abilities.

### Print graphic and the general flag mask

```vb
# Print graphic and the general flag mask
#
# Reads the extended help entry static graphic from tiledata.
#
# Array from 17 fields for valid graphic. All fields Integer, except name (String):
#
# - `[0] graphic` - graphic/type records.
# - `[1] flags` — low-order 32 flag bits.
# - `[2] name` - name from tiledata (String).
# - `[3] weight` - weight from tiledata.
# - `[4] layer` — equipment layer number.
# - `[5] count` is the Count field from tiledata, not the number of items in the world.
# - `[6] animId` - ID animations.
# - `[7] hue` - hue from tiledata.
# - `[8] lightIndex` — light source index.
# - `[9] height` - height graphic, not world height Z.
# - `[10] wet` - 1 if wet is installed, otherwise 0.
# - `[11] impassable` - 1 if impassable, otherwise 0.
# - `[12] surface` - 1 if surface, otherwise 0.
# - `[13] foliage` - 1 if foliage, otherwise 0.
# - `[14] door` - 1 if door, otherwise 0.
# - `[15] wall` - 1 if wall, otherwise 0.
# - `[16] container` - 1 if container, otherwise 0.
#
# For an invalid graphic, there are no reference properties: the short array `[переданный
# graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not
# Pascal record or a list of objects.

SUB Main()
    # data[0] repeats the transmitted graphic, data[1] is a general flag mask.
    # The mask can contain several bits at the same time; its numerical value is not serial.

    # data[0] repeats the transmitted graphic, data[1] is a general flag mask.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- data[0] repeats the transmitted graphic, data[1] is a general flag mask.
- The mask can contain several bits at the same time; its numerical value is not serial.

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
