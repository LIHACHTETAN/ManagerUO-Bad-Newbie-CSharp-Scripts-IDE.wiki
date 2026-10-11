[Українська](API-UO-SetMulPath) · [Русский](RU-API-UO-SetMulPath) · [English](EN-API-UO-SetMulPath) · [Deutsch](DE-API-UO-SetMulPath) · [Français](FR-API-UO-SetMulPath) · [Italiano](IT-API-UO-SetMulPath) · [Español](ES-API-UO-SetMulPath) · [繁體中文](ZH-TW-API-UO-SetMulPath) · [日本語](JA-API-UO-SetMulPath) · [한국어](KO-API-UO-SetMulPath)

# UO.SetMulPath

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetMulPath(object? arg0);
```

Saves the path string mulPath at runtime.

## Parameters

- `pathValue` — Text through ToString; saved as transmitted.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Assigns mulPath = ToString or the empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves the path string mulPath at runtime.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Assigns mulPath = ToString or the empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetMulPath("");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```
