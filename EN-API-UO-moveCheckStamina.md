[Українська](API-UO-moveCheckStamina) · [Русский](RU-API-UO-moveCheckStamina) · [English](EN-API-UO-moveCheckStamina) · [Deutsch](DE-API-UO-moveCheckStamina) · [Français](FR-API-UO-moveCheckStamina) · [Italiano](IT-API-UO-moveCheckStamina) · [Español](ES-API-UO-moveCheckStamina) · [繁體中文](ZH-TW-API-UO-moveCheckStamina) · [日本語](JA-API-UO-moveCheckStamina) · [한국어](KO-API-UO-moveCheckStamina)

# UO.moveCheckStamina

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? arg0);
```

Minimum stamina for movement commands.

## Parameters

- `value` — Optional new value. Integer >=0; the negative becomes 0. Zero turns off the threshold check.

## Return value

int is the current stored value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in the runtime state and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- Default is 1. The value 0 disables this local check; positive sets the minimum endurance. Below the threshold, the launch is rejected or movement is stopped rather than waiting for stamina to be restored.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read setting - direct script

**Parameters and execution flow:**

- There are no arguments, the state does not change.
- value is the numeric value of this setting.

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

### 2. Set Explicit Value - Script Function

**Parameters and execution flow:**

- value=15. Integer >=0; the negative becomes 0. Zero turns off the threshold check.
- applied shows the saved value, not the successful achievement of the goal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveCheckStamina(15);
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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
