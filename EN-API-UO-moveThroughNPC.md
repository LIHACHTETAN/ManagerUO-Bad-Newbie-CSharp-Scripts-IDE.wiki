[Українська](API-UO-moveThroughNPC) · [Русский](RU-API-UO-moveThroughNPC) · [English](EN-API-UO-moveThroughNPC) · [Deutsch](DE-API-UO-moveThroughNPC) · [Français](FR-API-UO-moveThroughNPC) · [Italiano](IT-API-UO-moveThroughNPC) · [Español](ES-API-UO-moveThroughNPC) · [繁體中文](ZH-TW-API-UO-moveThroughNPC) · [日本語](JA-API-UO-moveThroughNPC) · [한국어](KO-API-UO-moveThroughNPC)

# UO.moveThroughNPC

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

Allowing attempts to pass through characters.

## Parameters

- `value` — Optional new value. Integer >=0, negative becomes 0; positive permits the attempt. An explicit avoidMobiles specifies the reverse constraint for a single call.

## Return value

int is the current stored value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in the runtime state and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- Default is 1000. The value 0 saves loaded characters as obstacles; a value >0 allows an attempt to pass through them. This is not an endurance threshold: the values ​​1 and 1000 include the same regime. The server ban on access remains in effect.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read setting - direct script

**Parameters and execution flow:**

- There are no arguments, the state does not change.
- value is the numeric value of this setting.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

### 2. Set Explicit Value - Script Function

**Parameters and execution flow:**

- value=0. Integer >=0, negative becomes 0; positive permits the attempt. An explicit avoidMobiles specifies the reverse constraint for a single call.
- applied shows the saved value, not the successful achievement of the goal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Apply to one section of the script - script class

**Parameters and execution flow:**

- previous stores the initial setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after normal motion return.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
