[Українська](API-UO-SetShowZ) · [Русский](RU-API-UO-SetShowZ) · [English](EN-API-UO-SetShowZ) · [Deutsch](DE-API-UO-SetShowZ) · [Français](FR-API-UO-SetShowZ) · [Italiano](IT-API-UO-SetShowZ) · [Español](ES-API-UO-SetShowZ) · [繁體中文](ZH-TW-API-UO-SetShowZ) · [日本語](JA-API-UO-SetShowZ) · [한국어](KO-API-UO-SetShowZ)

# UO.SetShowZ

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetShowZ(object? arg0);
```

Changes the local flag showZ runtime.

## Parameters

- `stateValue` - 0 turns off; any non-zero integer includes.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes the local flag showZ runtime.

```csharp
UO.SetShowZ(1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Assigns showZ the value of 0 or 1 after NumberConversions.ToInt. This function itself does not change the coordinates and does not send the packet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```
