[Українська](API-UO-GetStaticTiles) · [Русский](RU-API-UO-GetStaticTiles) · [English](EN-API-UO-GetStaticTiles) · [Deutsch](DE-API-UO-GetStaticTiles) · [Français](FR-API-UO-GetStaticTiles) · [Italiano](IT-API-UO-GetStaticTiles) · [Español](ES-API-UO-GetStaticTiles) · [繁體中文](ZH-TW-API-UO-GetStaticTiles) · [日本語](JA-API-UO-GetStaticTiles) · [한국어](KO-API-UO-GetStaticTiles)

# UO.GetStaticTiles

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

Reads entries above the ground in one cell of the current map.

## Parameters

- `x` — X cell of the currently loaded map; world coordinate, not position inside the gump.
- `y` — Y cell of the currently loaded map; world coordinate, not position inside the gump.
- `map` — Card number. If this argument is not present in the selected form, the current map is used. The real client only reads tiles from the currently loaded map.

## Return value

Array is a flat sequence of int-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. The number of entries is equal to the length of the array / 3. For writing, i graphic is in `[i*3]`, Z is in `[i*3+1]`, hue is in `[i*3+2]`. An empty array means no entries or an inaccessible card/cell. Serial and layer number are not returned here.

## Behavior

- The data refers to the currently loaded map. Another card or unreachable cell results in an empty array. Direct tile queries may additionally report map mismatches; GetWorldCell and GetWorldTilesArray immediately return an empty array without such a message.
- Array indices start with 0. Check ArrayLength before reading the field. Z stands for world altitude; layer is the equipment property from tiledata, and index is the serial number of the cell entry.
- The current bridge lists Static, Multi and world Items in the cell chain. The name of the command does not limit the result solely to statics.mul entries. The chain order does not guarantee Z sort.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Count cell records - direct script

**Parameters and execution flow:**

- x/y/map selects the current cell.
- The length of the array is the number of fields. Dividing by 3 gives the number of entries.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Iterate through the graphic and height of all posts - script function

**Parameters and execution flow:**

- offset is the index of the first field of the next triple, increased by 3.
- The offset+2 check protects the entire record from being read.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read hue of first entry - script class

**Parameters and execution flow:**

- x+1 selects an adjacent cell.
- tiles[2] — color of the first entry; This is not the third tile.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
