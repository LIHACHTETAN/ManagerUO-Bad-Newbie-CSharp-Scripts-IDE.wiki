[Українська](API-UO-SetAutoBuyDelay) · [Русский](RU-API-UO-SetAutoBuyDelay) · [English](EN-API-UO-SetAutoBuyDelay) · [Deutsch](DE-API-UO-SetAutoBuyDelay) · [Français](FR-API-UO-SetAutoBuyDelay) · [Italiano](IT-API-UO-SetAutoBuyDelay) · [Español](ES-API-UO-SetAutoBuyDelay) · [繁體中文](ZH-TW-API-UO-SetAutoBuyDelay) · [日本語](JA-API-UO-SetAutoBuyDelay) · [한국어](KO-API-UO-SetAutoBuyDelay)

# UO.SetAutoBuyDelay

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetAutoBuyDelay(object? arg0);
```

Sets the automatic purchase delay and saves the current profile.

## Parameters

- `Value` — Required number of milliseconds. A negative value is limited to 0, a value greater than 65535 is limited to the number 65535. 0 disables the additional delay, but does not disable the automatic trading itself.

## Return value

void - no return value. Call as a separate line, then use GetAutoBuyDelay() to read the effective setting. If there is no profile, the setter does not save anything; getter in this state gives standard 3 ms.

## Behavior

- The setting is general for the current profile: changes in another script or UI are visible the next time you read it. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache.
- The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself.
- This is not delay MassMove, Drag/Drop or manual trading. The new value is applied when scheduling the next delay; the already assigned moment is not recalculated.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Set interval 350 ms - direct script

**Parameters and execution flow:**

- Value=350 — milliseconds between allowed automatic operations.
- The setting is saved in the current profile and is visible to other scripts.

```csharp
UO.SetAutoBuyDelay(350);
UO.Print(Convert.ToString(UO.GetAutoBuyDelay()));
```

### 2. Remove additional delay - script function

**Parameters and execution flow:**

- Value=0 has an independent meaning; is not replaced by the previous non-zero value.
- Only the delay changes. Rules, lists and a general automatic trading switch are set separately.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoBuyDelay(0);
    var actual = UO.GetAutoBuyDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Apply Calculated Value - Script Class

**Parameters and execution flow:**

- requested=70000 exceeds the maximum. applied reads the profile after setter restrictions.
- When the profile is loaded, the result will be 65535. To revert to the standard delay, explicitly call the setter with 3.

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
        var requested = 70000;
        UO.SetAutoBuyDelay(requested);
        var applied = UO.GetAutoBuyDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
