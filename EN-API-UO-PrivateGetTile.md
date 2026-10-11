[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Searches for the first graphic in the given range in the local cell.

## Parameters

- `x` — int world coordinates of the current map.
- `y` — int world coordinates of the current map.
- `unknown` — The legacy parameter int is preserved in the syntax, but the bridge does not use it.
- `minTile` — int inclusive boundaries graphic. The order does not change automatically; minTile>maxTile does not match.
- `maxTile` — int inclusive boundaries graphic. The order does not change automatically; minTile>maxTile does not match.

## Return value

string "0xXXXX" of the first matching graphic; "0x0000" - no match or map not loaded. The present graphic=0 also has this representation.

## Behavior

- PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Only Static does not filter and does not take hue/height into account.
- No Pathfinder/server request. For precise structured geometry, use GetWorldCell/ReadStaticsXY. Guard of a missing card returns the previous no-match sentinel.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Searches for the first graphic in the given range in the local cell.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- PrivateGetTile traverses the TNext chain of all cell objects in map order and compares graphic>=minTile && graphic<=maxTile. Only Static does not filter and does not take hue/height into account.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- No Pathfinder/server request. For precise structured geometry, use GetWorldCell/ReadStaticsXY. Guard of a missing card returns the previous no-match sentinel.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
