[Українська](API-UO-FilterSpeech) · [Русский](RU-API-UO-FilterSpeech) · [English](EN-API-UO-FilterSpeech) · [Deutsch](DE-API-UO-FilterSpeech) · [Français](FR-API-UO-FilterSpeech) · [Italiano](IT-API-UO-FilterSpeech) · [Español](ES-API-UO-FilterSpeech) · [繁體中文](ZH-TW-API-UO-FilterSpeech) · [日本語](JA-API-UO-FilterSpeech) · [한국어](KO-API-UO-FilterSpeech)

# UO.FilterSpeech

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? arg0);
```

Enables or disables the client speech filter.

## Parameters

- `enabled` — Optional value: without an argument, the filter is turned on; 0 turns off, non-zero int turns on.

## Return value

void - no return value.

## Behavior

- Writes the normalized flag to the runtime state and passes it to the manager. The filter affects the client's processing; server events and other log settings remain separate.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Enable without argument - direct script

**Parameters and execution flow:**

- A zero number of arguments means include, not read.

```csharp
UO.FilterSpeech();
```

### 2. Turn off - script function

**Parameters and execution flow:**

- An explicit 0 turns off the client filter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterSpeech(0);
    return null;
}
```

### 3. Turn On and Then Turn Off - Script Class

**Parameters and execution flow:**

- The filter turns on and clearly returns to the off state.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```
