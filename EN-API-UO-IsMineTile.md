[Українська](API-UO-IsMineTile) · [Русский](RU-API-UO-IsMineTile) · [English](EN-API-UO-IsMineTile) · [Deutsch](DE-API-UO-IsMineTile) · [Français](FR-API-UO-IsMineTile) · [Italiano](IT-API-UO-IsMineTile) · [Español](ES-API-UO-IsMineTile) · [繁體中文](ZH-TW-API-UO-IsMineTile) · [日本語](JA-API-UO-IsMineTile) · [한국어](KO-API-UO-IsMineTile)

# UO.IsMineTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

Checks the characteristics of a cell against local map data.

## Parameters

- `x` — int X cells of the current card; world coordinate, not a screen pixel.
- `y` — int Y cells of the current card; world coordinate, not a screen pixel.

## Return value

Numeric flag int: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

## Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock, case insensitive.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks the characteristics of a cell against local map data.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock, case insensitive.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```
