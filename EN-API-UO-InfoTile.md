[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Shows information about the current map's land/static object.

## Parameters

- `x` — World coordinate X. In one-argument form, Y is taken from the character.
- `y` — World coordinate Y. Two arguments specify X/Y; This command has no Z or map parameters.

## Return value

void - no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

## Behavior

- An interactive command without arguments opens the target cursor for ground/static; The choice of item or character is rejected. The selected tile is shown in the window and journal.
- A regular script with no arguments reads the character's X/Y without a target cursor. Coordinate shapes look specifically for the Land of the specified cell: they do not select a static Z layer.
- In command mode, the found land is also shown in the window. In a normal script, information is output to the log. To read static records in an array, use GetStaticTileData/GetWorldCell.
- The map must be loaded. If there is no land, there is no returned object - a message is displayed.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. The ground under the character - direct script

**Parameters and execution flow:**

- There are no arguments; in the procedure, X/Y is taken from the character.
- This is an output of information, not an Array or layer number.

```csharp
UO.InfoTile();
```

### 2. A given cell is a script function

**Parameters and execution flow:**

- x=1445, y=1690 — cell of the current card.
- The command describes the ground of this cell; for a static object you need an interactive selection or API read static.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Neighboring cell along X - scenario class

**Parameters and execution flow:**

- Only x is transmitted; Y remains the character's coordinate.
- Height and map are not specified as arguments.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
