[Українська](API-UO-GetStaticTileData) · [Русский](RU-API-UO-GetStaticTileData) · [English](EN-API-UO-GetStaticTileData) · [Deutsch](DE-API-UO-GetStaticTileData) · [Français](FR-API-UO-GetStaticTileData) · [Italiano](IT-API-UO-GetStaticTileData) · [Español](ES-API-UO-GetStaticTileData) · [繁體中文](ZH-TW-API-UO-GetStaticTileData) · [日本語](JA-API-UO-GetStaticTileData) · [한국어](KO-API-UO-GetStaticTileData)

# UO.GetStaticTileData

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

Reads the static graphic extended help entry from tiledata.

## Parameters

- `Tile` — Graphic/type of record, not serial and not an index inside the cell. The static table is selected by the command name itself.

## Return value

Array of 17 fields for a valid graphic. All fields are int except name (string):

- `[0] graphic` — graphic/type of entry.
- `[1] flags` — low-order 32 flag bits.
- `[2] name` — name from tiledata (string).
- `[3] weight` — weight from tiledata.
- `[4] layer` — equipment layer number.
- `[5] count` is the Count field from tiledata, not the number of items in the world.
- `[6] animId` - ID animations.
- `[7] hue` - hue from tiledata.
- `[8] lightIndex` — index of the light source.
- `[9] height` — graphic height, not world Z.
- `[10] wet` — 1 if wet is installed, otherwise 0.
- `[11] impassable` — 1 if impassable, otherwise 0.
- `[12] surface` — 1 if surface, otherwise 0.
- `[13] foliage` — 1 if foliage, otherwise 0.
- `[14] door` — 1 if door, otherwise 0.
- `[15] wall` — 1 if wall, otherwise 0.
- `[16] container` — 1 if container, otherwise 0.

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
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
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

- data[11] is a separate impassable field: 1 (condition met), 0 (condition not met).
- This check does not take into account other objects in the cell or the character's abilities.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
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
