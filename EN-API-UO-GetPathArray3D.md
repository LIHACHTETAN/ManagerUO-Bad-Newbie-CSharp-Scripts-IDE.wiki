[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Calculates an array of the complete path between two points in the world with height control and additional filters.

## Parameters

- `startX` — Initial world X, 0..65535.
- `startY` — Initial world Y, 0..65535.
- `startZ` — Initial height -128..127.
- `finishX` — Target world X, 0..65535.
- `finishY` — Target world Y, 0..65535.
- `finishZ` — Target height -128..127.
- `map` — Number of the currently loaded card, for example UO.WorldNum(). The other map gives an empty array including matching X/Y/Z.
- `accuracyXY` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires precise X/Y.
- `accuracyZ` — Height tolerance: abs(actual Z - required Z), limited by 0..255. Zero requires a precise altitude; 255 virtually disables the Z limit.
- `run` - Required compatible run flag. The request doesn't move anything; in this form, Optimized is always true, so run does not change the sequence of cells or the number of steps.
- `maxSteps` — Optional limit on the number of path edges, without a starting point. 0/negative/absent use the general limit 4096. Cells are considered here, in contrast to the observed changes in NewMoveXY.
- `maxDistance` — Optional limit on the initial distance max(abs(dx),abs(dy)) to the target. 0/absence disables it. This is not the allowed deviation during the traversal and not the length of the found path.
- `avoidMobiles` - true excludes X/Y loaded characters, except self, by snapshot at the beginning of the call; The height of this filter is not taken into account. Default is false. The normal client clearance check still applies.
- `avoidStatics` - true excludes a cell with any static entry, even traversable or at a different height. Default is false. This is a strict filter, and not just a ban on impassable walls.
- `allowDoors` - true allows a tentative path through a found door tile, even if the closed door fails the normal check. Default is false. The door doesn't open; access, Z and permeability must be checked again during execution.
- `allowDiagonal` - true/absent allows eight directions with angle checking; false - only four forward directions.

## Return value

Array of `[x,y,z]` records, each field is an int. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is ArrayLength(path)-1 only for a non-empty array. An empty array `[]` means that the full valid path is not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.

## Behavior

- The team only calculates the route; it does not start movement or open doors. To execute, use NewMoveXY/MoveXYZ and check their own result.
- The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals.
- No more than 4096 nodes opened and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections.
- In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time.
- The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation.
- SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Path at the same height with precise tolerance - direct script

**Parameters and execution flow:**

- The first three values ​​are the original X/Y/Z; the next three are the purpose.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 require precise position. run=false does not trigger walking.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. All parameters with filters are a script function

**Parameters and execution flow:**

- Target 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true remains a compatibility flag.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. The array may be empty.
- Door clearance is a planning assumption; there is no guarantee of opening and passage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Read Last Point Reached - Script Class

**Parameters and execution flow:**

- accuracyXY=2/accuracyZ=5 resolve the nearest suitable point; maxSteps=100.
- last is the last entry in the plan, not the character's current position. The team doesn't move him.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
