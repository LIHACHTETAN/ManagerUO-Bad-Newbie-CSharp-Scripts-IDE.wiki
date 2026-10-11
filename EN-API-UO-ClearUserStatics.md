[Українська](API-UO-ClearUserStatics) · [Русский](RU-API-UO-ClearUserStatics) · [English](EN-API-UO-ClearUserStatics) · [Deutsch](DE-API-UO-ClearUserStatics) · [Français](FR-API-UO-ClearUserStatics) · [Italiano](IT-API-UO-ClearUserStatics) · [Español](ES-API-UO-ClearUserStatics) · [繁體中文](ZH-TW-API-UO-ClearUserStatics) · [日本語](JA-API-UO-ClearUserStatics) · [한국어](KO-API-UO-ClearUserStatics)

# UO.ClearUserStatics

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClearUserStatics();
```

Removes all user static runtime entries and local static manager objects.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- State.UserStatics and manager objects are cleared. Uploaded map files and real server items are not deleted.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Clear state - direct script

**Parameters and execution flow:**

- Removes all user static runtime entries and local static manager objects.

```csharp
UO.ClearUserStatics();
```

### 2. Clear after setup - script function

**Parameters and execution flow:**

- Add a local static on the current cell, then remove all custom statics.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```
