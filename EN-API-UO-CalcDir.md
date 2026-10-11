[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calculates the direction from one world point to another. The character does not move.

## Parameters

- `Xfrom` — X coordinate of the starting point.
- `Yfrom` — Y coordinate of the starting point.
- `Xto` — X coordinate of destination.
- `Yto` — Y coordinate of destination.

## Return value

int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.

## Behavior

- Calculate coordinates only: no batches, no waiting, no map loading, no obstacle checking, no Z, no world map. The team does not search for a passable route and does not guarantee the achievement of the goal. The points must belong to the same coordinate system; avoiding obstacles can lengthen the path.
- All four parameters are needed. Send world coordinates int in the documented range 0..65535. object? in the signature indicates a universal adapter, not the item's ID. These commands do not have default values, coordinates inside the chest, fifth Z and overload with one object.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct calculation - direct script

**Parameters and execution flow:**

- Origin (100,100), destination (101,100): X increases, Y does not change. Main returns int 2 - east. The move command is not called.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Correctly checking the result is a function of the script

**Parameters and execution flow:**

- Both points are equal (100,100). direction=100 means a match, so Main returns string "already there". At different points, another branch will work. It is 100 that is checked, not true.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full script parsing - script class

**Parameters and execution flow:**

- When going from (20,20) to (19,21), X decreases, Y increases: UO.CalcDir returns 5. RebuildDirection shows all branches of this algorithm and also gives 5. Main returns "5:5". All four assistant parameters have the same coordinate meaning.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
