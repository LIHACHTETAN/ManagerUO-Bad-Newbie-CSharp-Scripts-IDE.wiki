[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

Reads or changes the active profile's transparency circle setting.

## Parameters

- `enabled` - int: 0 disables, any non-zero value enables. Without an argument, the setting is read only.

## Return value

Without argument int 1/0; the form with an argument returns null.

## Behavior

- Reading in the absence of a profile gives 0. An entry with no profile prints an error; if there is a profile, changes UseCircleOfTransparency and saves the profile. This is a visual customization of the client.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read setting - direct script

**Parameters and execution flow:**

- Reading does not change the profile.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2. Enable Transparency - Script Function

**Parameters and execution flow:**

- The recording keeps the transparency circle turned on.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3. Restore Previous Value - Script Class

**Parameters and execution flow:**

- The saved flag is restored after a temporary change of setting.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
