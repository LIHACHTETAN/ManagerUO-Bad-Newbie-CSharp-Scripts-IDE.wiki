[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetSilentMode(object? arg0);
```

Changes the local flag SilentMode runtime.

## Parameters

- `Value` - 0 turns off; any non-zero integer includes.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

```csharp
UO.SetSilentMode(1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Stores SilentMode as 0/1. GumpLinesResult reads the flag: with 0 the non-empty results GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription are additionally printed into a text window and open it; with 1 this additional display is suppressed. The returned array does not change. Other Print, sounds and server messages are not suppressed.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
