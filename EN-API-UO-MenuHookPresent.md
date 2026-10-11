[Українська](API-UO-MenuHookPresent) · [Русский](RU-API-UO-MenuHookPresent) · [English](EN-API-UO-MenuHookPresent) · [Deutsch](DE-API-UO-MenuHookPresent) · [Français](FR-API-UO-MenuHookPresent) · [Italiano](IT-API-UO-MenuHookPresent) · [Español](ES-API-UO-MenuHookPresent) · [繁體中文](ZH-TW-API-UO-MenuHookPresent) · [日本語](JA-API-UO-MenuHookPresent) · [한국어](KO-API-UO-MenuHookPresent)

# UO.MenuHookPresent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.MenuHookPresent();
```

Reads the presence of registered menu hooks.

## Parameters

There are no parameters.

## Return value

Numeric flag int: 1 - _manager.HasMenuHooks, 0 - no hooks. The menu itself may still be missing.

## Behavior

- Reads the presence of registered menu hooks. Doesn't wait for a menu, doesn't check for server gump, and doesn't consume a hook.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the presence of registered menu hooks.

```csharp
UO.Print(UO.MenuHookPresent());
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads the presence of registered menu hooks. Doesn't wait for a menu, doesn't check for server gump, and doesn't consume a hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
