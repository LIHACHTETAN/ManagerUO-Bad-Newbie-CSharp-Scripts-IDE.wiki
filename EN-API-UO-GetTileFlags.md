[Українська](API-UO-GetTileFlags) · [Русский](RU-API-UO-GetTileFlags) · [English](EN-API-UO-GetTileFlags) · [Deutsch](DE-API-UO-GetTileFlags) · [Français](FR-API-UO-GetTileFlags) · [Italiano](IT-API-UO-GetTileFlags) · [Español](ES-API-UO-GetTileFlags) · [繁體中文](ZH-TW-API-UO-GetTileFlags) · [日本語](JA-API-UO-GetTileFlags) · [한국어](KO-API-UO-GetTileFlags)

# UO.GetTileFlags

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

Reads the bitmask of the graphic properties from the tiledata entry.

## Parameters

- `group` - 0 - land table; 1 - table of static graphic. The implementation considers any non-null group to be a second table; use 0 or 1.
- `tileId` — Graphic/type of entry in tiledata, usually an integer 0…65535. This is not a serial of an object and not an index of statics inside a cell.

## Return value

int — low 32 bits of tiledata flags. The most significant bit set results in a negative sign number. 0 means the absence of these flags or invalid tileId; This is not an independent sign of an error and is not a bool. Multiple properties can be set at the same time.

## Behavior

- This command reads the graphic help entry; world coordinates are not needed. group=0 and group=1 select different tables even if tileId is the same.
- The property is read from the graphic data, not from the current state of a particular item.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read the property of a known static graphic - direct script

**Parameters and execution flow:**

- group=1 selects static tiledata; tileId=0x0CCA - graphic tree.
- value contains the result described in the Returns section; its meaning does not coincide with serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read the graphic property of the found item - script function

**Parameters and execution flow:**

- FindType returns serial. GetType turns it into a numeric graphic.
- group=1 is used for items; in tileId graphic is transmitted, not item.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read the property of the ground under the character - scenario class

**Parameters and execution flow:**

- The first two arguments GetLandscapeTile are the current world X/Y; the third is the current map.
- land[0] contains a graphic of land. group=0 selects land tiledata. For GetTileLayer/GetTileHeight the ground gives 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
