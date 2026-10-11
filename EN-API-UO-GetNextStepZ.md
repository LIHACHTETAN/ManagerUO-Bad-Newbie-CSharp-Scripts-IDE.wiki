[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calculates the estimated height of the next step in the specified direction.

## Parameters

- `CurrX` — Initial world X, usually UO.GetX().
- `CurrY` — Initial world Y, usually UO.GetY().
- `DestX` — X destination. To check one specific step, pass an adjacent cell.
- `DestY` — Y destination; together with DestX, it sets the direction of one step, rather than the full route.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.
- `CurrZ` — Initial height Z, usually UO.GetZ(); geometric calculation uses the range -128..127.

## Return value

int — calculated Z of the next step; 0 and negative numbers are valid heights. When a character or other card 0 is disabled. The method returns the Z component of the check even if it fails; the number itself is not confirmation of passage. For flag and height together, use IsWorldCellPassable and read [0]/[1].

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- Z height, graphic/type, hue color, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.
- The calculation does not take a step and does not open the door. It checks the local geometry; the server may reject the actual movement. If bridge does not return Z, CurrZ is used.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Find out the estimated height of the eastern step - direct script

**Parameters and execution flow:**

- Six parameters: original X/Y, neighboring X/Y, map and original Z. nextZ - height, not true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Separate trip from true altitude 0 - script function

**Parameters and execution flow:**

- The call is made only when there is a known connection. Between checking and reading, the connection may be lost; Z=0 is still not a success code.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check next step from current height - script class

**Parameters and execution flow:**

- The coordinates of the source and target cells are transmitted separately. The result is the expected height, even with obstruction; the pass flag separately gives IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
