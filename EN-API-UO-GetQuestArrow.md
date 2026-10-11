[Українська](API-UO-GetQuestArrow) · [Русский](RU-API-UO-GetQuestArrow) · [English](EN-API-UO-GetQuestArrow) · [Deutsch](DE-API-UO-GetQuestArrow) · [Français](FR-API-UO-GetQuestArrow) · [Italiano](IT-API-UO-GetQuestArrow) · [Español](ES-API-UO-GetQuestArrow) · [繁體中文](ZH-TW-API-UO-GetQuestArrow) · [日本語](JA-API-UO-GetQuestArrow) · [한국어](KO-API-UO-GetQuestArrow)

# UO.GetQuestArrow

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? arg0);
```

Reads the position of the server task arrow. Allows the script to know where the arrow received from the server is pointing; She doesn't read the Track command.

## Parameters

- `point` - Deprecated optional placeholder. The UO.GetQuestArrow(point) form is retained for compatibility; the argument is not read or modified. Use UO.GetQuestArrow() and its return array.

## Return value

Array [exists, x, y], exactly three integers. [0] - 1 (true), if there is a server arrow, otherwise 0 (false); [1] - X, [2] - Y. Without arrow [0, 0, 0]. Only the [0] field is a logical attribute; the entire array is not bool. If there are several arrows, the first saved one is read, there is no choice by ID.

## Behavior

- Server and local arrows are stored separately. Track(0) does not remove the server arrow. Without graphics, the marker is saved and appears when the window is opened. Closing the game window does not remove markers; breaking the connection clears them. The server can move or remove its arrow. Coordinates do not prove that the goal is achievable.
- Cell coordinates on the current map, not window pixels. Z and map number are not accepted. Select an existing point on your map; the team does not check terrain, plot a route, or follow a moving target.
- Deprecated optional placeholder. The UO.GetQuestArrow(point) form is retained for compatibility; the argument is not read or modified. Use UO.GetQuestArrow() and its return array.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct application - direct script

**Parameters and execution flow:**

- First, [0] is checked; then [1]/[2] can be read as X/Y. Don't pass the entire array as serial or bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Game condition - scenario function

**Parameters and execution flow:**

- Copies the coordinates of the server arrow to the local Track marker. This is not a movement. If the server later moves the arrow, the local one will remain at the same point.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- ArrowDistance returns the distance UO.GetDistance(x,y) to the server point or −1 if there is no arrow. At a distance of up to two cells, only the local Track is removed, the server arrow remains.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
