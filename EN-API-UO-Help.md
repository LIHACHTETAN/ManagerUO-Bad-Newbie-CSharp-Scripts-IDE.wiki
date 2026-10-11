[Українська](API-UO-Help) · [Русский](RU-API-UO-Help) · [English](EN-API-UO-Help) · [Deutsch](DE-API-UO-Help) · [Français](FR-API-UO-Help) · [Italiano](IT-API-UO-Help) · [Español](ES-API-UO-Help) · [繁體中文](ZH-TW-API-UO-Help) · [日本語](JA-API-UO-Help) · [한국어](KO-API-UO-Help)

# UO.Help

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Help();
```

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Modifies or displays only the specified local data. This command does not have server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Shows local hint about C# IDE.

```csharp
UO.Help();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias displays a line about UO.*, the configured chat prefix and Options > C# IDE > Manual via SystemMessage. A help request is not sent to the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Help();
    UO.OpenIDE();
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```
