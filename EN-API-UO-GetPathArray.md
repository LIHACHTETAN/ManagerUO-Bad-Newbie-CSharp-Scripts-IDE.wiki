[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Returns the path from the character's current position to X/Y without performing a move.

## Parameters

- `Xdst` — World X coordinate of destination, 0..65535. This is not serial and not a position inside the gump.
- `x` — World X coordinate of destination, 0..65535. This is not serial and not a position inside the gump.
- `Ydst` — World Y coordinate of destination, 0..65535.
- `y` — World Y coordinate of destination, 0..65535.
- `Optimized` - true allows diagonal transitions; false leaves four straight directions in this compatible form. This is different from MoveXY's Optimized meaning.
- `Accuracy` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires precise X/Y.

## Return value

Array of `[x,y,z]` records, each field is an int. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is ArrayLength(path)-1 only for a non-empty array. An empty array `[]` means that the full valid path is not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.

## Behavior

- The team only calculates the route; it does not start movement or open doors. To execute, use NewMoveXY/MoveXYZ and check their own result.
- The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals.
- No more than 4096 nodes opened and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections.
- In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time.
- The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation.
- SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position.
- The current card, source X/Y/Z and target Z are taken from the character. Tolerance Z=255. There are no additional mobiles/statics filters or permission for closed doors in four-argument form.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Find out the number of steps - direct script

**Parameters and execution flow:**

- Xdst - five cells to the east; Ydst former; Optimized=true; Accuracy=0.
- count includes the starting point. Subtraction 1 is performed only after checking for a non-empty array.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Enumerate route coordinates - script function

**Parameters and execution flow:**

- Target 1445/1690; Optimized=false excludes diagonals; Accuracy=1 resolves the closest cell in the tolerance square.
- point[0]/[1]/[2] - X/Y/Z. It is not a graphic, serial or surface type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check Path Before Individual Move Command - Script Class

**Parameters and execution flow:**

- The first team only counts the path. The second one checks/executes the movement again, callback=0, timeout=5000.
- If you just need to go, the preliminary GetPathArray is optional and adds work.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
