[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calculates the distance in cells between two world points: the greatest of the absolute differences between X and Y.

## Parameters

- `Xfrom` — X coordinate of the starting point.
- `Yfrom` — Y coordinate of the starting point.
- `Xto` — X coordinate of destination.
- `Yto` — Y coordinate of destination.

## Return value

int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.

## Behavior

- Calculate coordinates only: no batches, no waiting, no map loading, no obstacle checking, no Z, no world map. The team does not search for a passable route and does not guarantee the achievement of the goal. The points must belong to the same coordinate system; avoiding obstacles can lengthen the path.
- All four parameters are needed. Send world coordinates int in the documented range 0..65535. object? in the signature indicates a universal adapter, not the item's ID. These commands do not have default values, coordinates inside the chest, fifth Z and overload with one object.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct calculation - direct script

**Parameters and execution flow:**

- From (100,100) to (103,104): the absolute differences are 3 and 4, with a maximum of 4. Main returns int 4.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. Correctly checking the result is a function of the script

**Parameters and execution flow:**

- From (100,100) to (101,99) the distance is 1. A separate comparison of distance<=2 gives true=1. Main returns "1:1": the first unit is the distance, the second is the logical result of the comparison.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. Full script parsing - script class

**Parameters and execution flow:**

- UO.Dist returns 4. RebuildTileDistance calculates the differences via Abs, compares them and returns the larger one, so does 4. Main returns "4:4". The assistant is fully shown in the example and is not another engine command.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
