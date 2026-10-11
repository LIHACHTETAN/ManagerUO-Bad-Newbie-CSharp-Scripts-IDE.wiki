[Українська](API-UO-UnsetReceivingContainer) · [Русский](RU-API-UO-UnsetReceivingContainer) · [English](EN-API-UO-UnsetReceivingContainer) · [Deutsch](DE-API-UO-UnsetReceivingContainer) · [Français](FR-API-UO-UnsetReceivingContainer) · [Italiano](IT-API-UO-UnsetReceivingContainer) · [Español](ES-API-UO-UnsetReceivingContainer) · [繁體中文](ZH-TW-API-UO-UnsetReceivingContainer) · [日本語](JA-API-UO-UnsetReceivingContainer) · [한국어](KO-API-UO-UnsetReceivingContainer)

# UO.UnsetReceivingContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.UnsetReceivingContainer();
```

Clears the saved reception container.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- UnsetReceivingContainer assigns ReceivingContainer=0. Subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.
- Modifies or displays only the specified local data. This command does not have server confirmation.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Clears the saved reception container.

```csharp
UO.UnsetReceivingContainer();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- UnsetReceivingContainer assigns ReceivingContainer=0. Subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
