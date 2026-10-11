[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetRec();
```

Prepares the recording of the next legacy command UO.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias clears state. RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.
- This does not record all mouse actions, any UO getters or server events. Repeats only one command from a supported legacy-dispatcher. The old save is erased immediately.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.
- The entry preserves the argument types int, double, string, recursive Array, and void. Other Objects are written as text ToString; the live object/handle is not restored when repeated.
- RecordedAction is the general state of the profile, and recordNextLegacyAction/replayingLegacyAction are the private fields of this InjectionApiUO. Only this instance records its next legacy call. Another script can clear or redo a shared write, but does not consume that instance's write wait flag.
- Only SetRec() is registered, strictly without arguments. It clears RecordedAction immediately, so remain() returns 0 before a subsequent legacy action is written by that instance; Enabling write wait does not itself create a saved action. remain() only reads and does not consume the wait flag.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Prepares the recording of the next legacy command UO.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias clears state. RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This does not record all mouse actions, any UO getters or server events. Repeats only one command from a supported legacy-dispatcher. The old save is erased immediately.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
