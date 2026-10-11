[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Reads or queries the character's combat mode.

## Parameters

- `mode` — Optional int: 0 disables, any non-zero value enables. The form without arguments only reads.

## Return value

No arguments Numeric flag int: 1 - current Player in combat mode, 0 - peaceful mode/no Player. With mode - null, there is no result.

## Behavior

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.
- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads or queries the character's combat mode.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
