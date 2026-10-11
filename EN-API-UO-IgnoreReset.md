[Українська](API-UO-IgnoreReset) · [Русский](RU-API-UO-IgnoreReset) · [English](EN-API-UO-IgnoreReset) · [Deutsch](DE-API-UO-IgnoreReset) · [Français](FR-API-UO-IgnoreReset) · [Italiano](IT-API-UO-IgnoreReset) · [Español](ES-API-UO-IgnoreReset) · [繁體中文](ZH-TW-API-UO-IgnoreReset) · [日本語](JA-API-UO-IgnoreReset) · [한국어](KO-API-UO-IgnoreReset)

# UO.IgnoreReset

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.IgnoreReset();
```

Clears the normal list of ignored serial.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the overall bridge session.
- Does not clear named AddIgnoreList, delete objects, or reset the results of FindType.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Clears the normal list of ignored serial.

```csharp
UO.IgnoreReset();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the overall bridge session.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not clear named AddIgnoreList, delete objects, or reset the results of FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```
