[Українська](API-UO-SetDressSpeed) · [Русский](RU-API-UO-SetDressSpeed) · [English](EN-API-UO-SetDressSpeed) · [Deutsch](DE-API-UO-SetDressSpeed) · [Français](FR-API-UO-SetDressSpeed) · [Italiano](IT-API-UO-SetDressSpeed) · [Español](ES-API-UO-SetDressSpeed) · [繁體中文](ZH-TW-API-UO-SetDressSpeed) · [日本語](JA-API-UO-SetDressSpeed) · [한국어](KO-API-UO-SetDressSpeed)

# UO.SetDressSpeed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetDressSpeed(object? arg0);
```

Sets a pause between requests to change clothes.

## Parameters

- `delayms` — int, milliseconds. The value is limited to 10..10000 inclusive.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). The operations of saved sets take advantage of this; the speed of actions allowed by the server does not change.
- A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Sets a pause between requests to change clothes.

```csharp
UO.SetDressSpeed(250);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). The operations of saved sets take advantage of this; the speed of actions allowed by the server does not change.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```
