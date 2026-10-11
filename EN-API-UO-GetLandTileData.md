[Українська](API-UO-GetLandTileData) · [Русский](RU-API-UO-GetLandTileData) · [English](EN-API-UO-GetLandTileData) · [Deutsch](DE-API-UO-GetLandTileData) · [Français](FR-API-UO-GetLandTileData) · [Italiano](IT-API-UO-GetLandTileData) · [Español](ES-API-UO-GetLandTileData) · [繁體中文](ZH-TW-API-UO-GetLandTileData) · [日本語](JA-API-UO-GetLandTileData) · [한국어](KO-API-UO-GetLandTileData)

# UO.GetLandTileData

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Reads the extended land reference record from tiledata.

## Parameters

- `Tile` — Graphic/type of record, not serial and not an index inside the cell. The land table is chosen by the team name itself.

## Return value

Array of 7 fields for a valid graphic. All fields are int except name (string):

- `[0] graphic` — graphic/type of entry.
- `[1] flags` — low-order 32 flag bits.
- `[2] name` — name from tiledata (string).
- `[3] texId` - ID ground textures.
- `[4] wet` — 1 if wet is installed, otherwise 0.
- `[5] impassable` — 1 if impassable, otherwise 0.
- `[6] noDiagonal` — 1 if noDiagonal, otherwise 0.

For an invalid graphic, there are no reference properties: the short array `[переданный graphic, 0, ""]` is returned. Check the full length before reading the properties. This is not a Pascal record or a list of objects.

## Behavior

- The command reads tiledata and does not require an item with this graphic in the world. Flags describe the resource; the result does not replace a full route check.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read entry name - direct script

**Parameters and execution flow:**

- Tile — numeric graphic of the selected table.
- data[2] contains the name. Length check separates a full entry from a short entry of invalid graphic.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check Individual Boolean Flag - Script Function

**Parameters and execution flow:**

- data[5] is a separate impassable field: 1 (condition met), 0 (condition not met).
- This check does not take into account other objects in the cell or the character's abilities.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Output graphic and general flag mask - script class

**Parameters and execution flow:**

- data[0] repeats the transmitted graphic, data[1] is a general flag mask.
- The mask can contain several bits at the same time; its numeric value is not serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
