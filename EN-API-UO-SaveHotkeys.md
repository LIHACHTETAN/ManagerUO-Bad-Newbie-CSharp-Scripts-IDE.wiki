[Українська](API-UO-SaveHotkeys) · [Русский](RU-API-UO-SaveHotkeys) · [English](EN-API-UO-SaveHotkeys) · [Deutsch](DE-API-UO-SaveHotkeys) · [Français](FR-API-UO-SaveHotkeys) · [Italiano](IT-API-UO-SaveHotkeys) · [Español](ES-API-UO-SaveHotkeys) · [繁體中文](ZH-TW-API-UO-SaveHotkeys) · [日本語](JA-API-UO-SaveHotkeys) · [한국어](KO-API-UO-SaveHotkeys)

# UO.SaveHotkeys

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SaveHotkeys();
```

Saves macros and hotkeys.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.
- Modifies or displays only the specified local data. This command does not have server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves macros and hotkeys.

```csharp
UO.SaveHotkeys();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```
