[Українська](API-UO-WaitingMenu) · [Русский](RU-API-UO-WaitingMenu) · [English](EN-API-UO-WaitingMenu) · [Deutsch](DE-API-UO-WaitingMenu) · [Français](FR-API-UO-WaitingMenu) · [Italiano](IT-API-UO-WaitingMenu) · [Español](ES-API-UO-WaitingMenu) · [繁體中文](ZH-TW-API-UO-WaitingMenu) · [日本語](JA-API-UO-WaitingMenu) · [한국어](KO-API-UO-WaitingMenu)

# UO.WaitingMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.WaitingMenu();
```

Reads _world.ServerMenus.Snapshot().Length != 0.

## Parameters

There are no parameters.

## Return value

Numeric flag int: 1 - ServerMenus has at least one menu, 0 - does not. This is having a menu, not waiting for a script.

## Behavior

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separate from regular server gumps and context menus.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separate from regular server gumps and context menus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
