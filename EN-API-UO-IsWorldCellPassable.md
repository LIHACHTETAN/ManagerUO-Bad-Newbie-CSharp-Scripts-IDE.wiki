[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Checks one transition to an adjacent world cell and returns the passable flag along with the height.

## Parameters

- `CurrX` — Mandatory world X coordinate of the source cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `CurrY` — Mandatory world Y coordinate of the source cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `CurrZ` — Mandatory initial height −128..127. This is the height of the world, not the floor number. Invalid height is rejected and not trimmed.
- `DestX` — Mandatory world X coordinate of the target cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `DestY` — Mandatory world Y coordinate of the target cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `DestZ` — Mandatory input spare Z, usually CurrZ. This is not a var: the variable does not change and does not set the required floor. Read the calculated height from the result [1]. This bridge always returns its height; the argument is needed for compatibility with the Pascal form.
- `WorldNum` — Mandatory map number: UO.WorldNum(). Only the current map with known dimensions is checked; The other map won't load.

## Return value

Array of two int: [0] - passability, 1 (condition met), 0 (condition not met); [1] - calculated Z. Only the first element is logical. The array itself cannot be compared to true. Height 0/negative is acceptable; for [0]=0 the height does not prove reachability. Rejecting arguments returns [0, CurrZ].

## Behavior

- No movement, doors opening, crosshairs or network packets. The existing local geometry is read; the server may later reject the step. Two requests may see different states.
- The adjacent cell is accepted (the X/Y difference is no more than 1). A more distant target, going beyond the map, absence of a character/card and IsDestroyed give a refusal before calculation. For a complete route, use GetPathArray or NewMoveXY.
- The same valid X/Y gives [1, CurrZ] without collision checking: no step needed. This is not a test of the ability to escape from the cage. The character's condition and current Pathfinder rules affect the adjacent step; without loaded geometry it may be rejected.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check the cell to the east - direct script

**Parameters and execution flow:**

- x/y/z is the starting position, x+1/y is the adjacent cell, the sixth parameter z is the spare Z, the last one is the current card. result[0] is checked before using result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read Z without changing input argument - script function

**Parameters and execution flow:**

- proposedZ remains 0 after calling. targetZ is taken from result[1], not from the argument. On failure, the example makes no inferences about height.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full function IsCellOpen - script class

**Parameters and execution flow:**

- The full helper below Main accepts source X/Y/Z, target X/Y and map. It adds the required sixth argument and returns only the int 1/0, not an array. Therefore, the result IsCellOpen can be compared with true. The code does not move the character.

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
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
