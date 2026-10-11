[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Returns an extended record of one record above the ground of the selected cell.

## Parameters

- `x` — X cell of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cell of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.
- `index` — The sequence number of the record in the results GetStaticTiles, starting with 0. This is not a graphic, not a Z, and not an equipment layer. In the form of 3 arguments, index comes third; in the form of 4 arguments map third, index fourth.

## Return value

Array of 11 fields of one record; indices start with 0:

- `[0] kind` — string: "land", "static", or "object".
- `[1] serial` — int: serial of a dynamic item; for land/static is 0.
- `[2] graphic` — int: graphics type.
- `[3] x`, `[4] y` - int: world coordinates of the cell.
- `[5] z` - int: the height of the base in the world.
- `[6] hue` - int: color, near the ground 0.
- `[7] flags` - int: low 32 bits of tiledata flags.
- `[8] name` — string: name from tiledata.
- `[9] layer` - int: layer of equipment from tiledata, near the ground 0; not a static index.
- `[10] height` - int: graphic height from tiledata, near the ground 0; not the Z coordinate.

An empty array `[]` means no entry or an inaccessible card/cell. For GetStaticTileAt, a negative/too large index also produces `[]`; index overflow does not select someone else's entry.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check ArrayLength before reading the field. Z stands for world altitude; layer is the equipment property from tiledata, and index is the serial number of the cell entry.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read type, Z and layer separately - direct script

**Parameters and execution flow:**

- x/y — character position; the card is lowered and selected automatically. For GetStaticTileAt index=0 means the first entry.
- The fields [2], [5], [9] have different meanings; all are read only after checking the length of 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Get graphic name and height - script function

**Parameters and execution flow:**

- The same coordinates are used; GetStaticTileAt reads index=0.
- tile[8] is the title string, tile[10] is the height dimension from tiledata, not the Z base.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Prepare target by type and coordinates - script class

**Parameters and execution flow:**

- WaitTargetTile gets graphic, x, y, z from fields 2…5.
- This is just preparation for the next target. The example does not trigger a tool or spell. serial=0 for statics should not be passed as ID of the item.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
