[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Searches for Static/Multi/Item entries by graphic/type in a rectangle.

## Parameters

- `Xmin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `Ymin` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `Xmax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `Ymax` — World coordinates of two angles, inclusive; 0..65535. The rearranged angles are normalized. Area no more than 1 000 000 cells; invalid boundaries cause a script error before the map is read.
- `WorldNum` — Map/facet 0..255; use UO.WorldNum(). Another map gives an empty Array. If the map changes between chunks, the partial result is discarded.
- `TileTypes` — Array of numeric graphic/type; every matching type is included. Repeating type does not duplicate entries. A scalar is also accepted as one type. An empty Array means all type; an array of one 0 searches only 0.

## Return value

Array of entries [graphic, X, Y, Z, hue]; all fields are int. graphic - type, Z - base, hue - color. Multiple cell entries remain separate. No matches: empty Array. The quantity is ArrayLength(result), not the result itself. The indices start with 0. This is not a bool, serial or Pascal record; there is no seventh output parameter.

## Behavior

- Local data is read. Search does not change FindItem/FindCount and does not perform a move, target, or network command.
- Order: X ascending, within X - Y ascending. Records of one cell preserve the order of bridge; it is not sorted by distance or height.
- The search is processed in chunks of up to 32 cells with a soft budget of about 1 ms. Cancellation is checked between servings. A complex cell or cold read may go over budget. It is better to divide a large area; the world can change while reading.
- The current client's Static branch includes Static, Multi and Item from the cell, including loaded items on the ground; Land and Mobile are not included. It is wider than the classic selection of only static files.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Search near a character - direct script

**Parameters and execution flow:**

- x/y — position self, map — current map. The region 3×3 includes the boundaries. In Ex two type are transmitted, in normal form one. Change the samples to suit your resources; this is a graphic, not a ID object.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Rearranged angles and output of all fields - script function

**Parameters and execution flow:**

- The region 2×2 is transferred from the larger angle to the smaller one. The algorithm itself normalizes the boundaries. row - one record; PrintTile is declared in its entirety and only formats numbers, without moving anything. graphic - type, x/y - coordinates, z - height, hue - color. For land, a conditional hue=0 is passed: there is no color field in the land record.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Re-Poll with Retry Limit - Script Class

**Parameters and execution flow:**

- No more than three searches for one cell; between attempts WaitAsync(250). Each call creates a new result. Zero length means there are no matches now, rather than the object being permanently missing from the server.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
