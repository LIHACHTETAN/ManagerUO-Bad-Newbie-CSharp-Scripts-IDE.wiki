[Українська](API-UO-CloseMenu) · [Русский](RU-API-UO-CloseMenu) · [English](EN-API-UO-CloseMenu) · [Deutsch](DE-API-UO-CloseMenu) · [Français](FR-API-UO-CloseMenu) · [Italiano](IT-API-UO-CloseMenu) · [Español](ES-API-UO-CloseMenu) · [繁體中文](ZH-TW-API-UO-CloseMenu) · [日本語](JA-API-UO-CloseMenu) · [한국어](KO-API-UO-CloseMenu)

# UO.CloseMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CloseMenu();
```

Cancels all active old server menus via CancelForYoko.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- Iterates through snapshot ServerMenus and discards each model. Does not remove automatic menu hooks and does not close arbitrary gump/interface windows.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Cancel open menus - direct script

**Parameters and execution flow:**

- Cancellation applies to old MenuGump/server menus.

```csharp
UO.CloseMenu();
```

### 2. Remove hooks and cancel menu - script function

**Parameters and execution flow:**

- Automatic selection and open menus are handled by separate commands.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

### 3. Cancel After View - Script Class

**Parameters and execution flow:**

- A snapshot of the list is saved in items even after canceling the menu.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
