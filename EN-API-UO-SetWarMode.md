[Українська](API-UO-SetWarMode) · [Русский](RU-API-UO-SetWarMode) · [English](EN-API-UO-SetWarMode) · [Deutsch](DE-API-UO-SetWarMode) · [Français](FR-API-UO-SetWarMode) · [Italiano](IT-API-UO-SetWarMode) · [Español](ES-API-UO-SetWarMode) · [繁體中文](ZH-TW-API-UO-SetWarMode) · [日本語](JA-API-UO-SetWarMode) · [한국어](KO-API-UO-SetWarMode)

# UO.SetWarMode

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetWarMode(object? arg0);
```

Requests the character's combat or peaceful mode.

## Parameters

- `Value` - 0 - peaceful mode; any non-zero integer is combat mode.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.
- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the character's combat or peaceful mode.

```csharp
UO.SetWarMode(1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetWarMode(0);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```
