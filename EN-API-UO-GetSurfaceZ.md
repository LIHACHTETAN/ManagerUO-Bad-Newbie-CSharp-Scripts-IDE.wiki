[Українська](API-UO-GetSurfaceZ) · [Русский](RU-API-UO-GetSurfaceZ) · [English](EN-API-UO-GetSurfaceZ) · [Deutsch](DE-API-UO-GetSurfaceZ) · [Français](FR-API-UO-GetSurfaceZ) · [Italiano](IT-API-UO-GetSurfaceZ) · [Español](ES-API-UO-GetSurfaceZ) · [繁體中文](ZH-TW-API-UO-GetSurfaceZ) · [日本語](JA-API-UO-GetSurfaceZ) · [한국어](KO-API-UO-GetSurfaceZ)

# UO.GetSurfaceZ

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Reads the average height of the ground surface in a cell.

## Parameters

- `X` — World coordinate X of the cell of the current map, not the position in the gump.
- `Y` — World Y coordinate of the current map cell.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.

## Return value

int — Land.AverageZ, including negative height and 0. If there is no map/ground or a map mismatch, 0 is returned, so this value does not distinguish missing data from the true height 0. This is not bool, the floor or the height of the nearest static.

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- Z height, graphic/type, hue color, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Average height under character - direct script

**Parameters and execution flow:**

- All three parameters relate to the current cell of the map. z is a numerical height, not the result of movement.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

### 2. Check ground availability before reading - script function

**Parameters and execution flow:**

- GetMapCell is needed to distinguish missing data from height 0. The map may still change between two calls.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Show Change in Average Height to East - Scenario Class

**Parameters and execution flow:**

- The difference shows the slope of the earth. This example does not move anything and does not calculate the route.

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
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
