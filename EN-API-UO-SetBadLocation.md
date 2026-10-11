[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ, PMove and requests GetPathArray/GetPathArray3D.

## Parameters

- `X` — World X of excluded cell.
- `Y` — World Y of excluded cell.

## Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

## Behavior

- The key consists of X/Y, no map and Z. The coordinates must be integers within 0..65535; going out of range causes a script error.
- Prohibitions apply to the runtime of the calling script. The new route or request receives a snapshot of it. An already running route saves its snapshot, including internal recalculation. After changing the list, start a new route.
- This is not a map change: normal manual movement and other runtime routes do not receive this ban. You can leave the original square, even if it is marked as forbidden.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Exclude neighboring cell from calculation - direct script

**Parameters and execution flow:**

- X/Y - cell east of the character.
- If a traversal is possible, another full path is returned; the character doesn't move.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Add two cells - script function

**Parameters and execution flow:**

- Each call adds one X/Y pair.
- Repeating a pair does not create a second separate prohibition; Z is not a parameter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. Set a known obstacle in an adjacent cell - scenario class

**Parameters and execution flow:**

- Replace the coordinates with a really impassable cell. The command sets up local route data and does not create an object in the world.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
