[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetAutoSellDelay();
```

Reads the current automatic sale delay from the customer profile.

## Parameters

There are no parameters.

## Return value

int — current delay in milliseconds. The values ​​written by the setter are limited to 0…65535. 0 means no additional delay; this is not a mistake. If there is no loaded profile, 3 is returned. Reading does not return the item quantity or confirm the transaction.

## Behavior

- The setting is general for the current profile: changes in another script or UI are visible the next time you read it. Zero is a valid setting, not a sign of missing data and not a reason to return the old script cache.
- The default value is 3 ms. After sending an automatic operation, the manager sets the time for the next allowed operation. Vendor lists that arrived earlier are not processed by this pass; getter does not trigger a wait and does not send a buy/sell itself.
- This is not delay MassMove, Drag/Drop or manual trading. The new value is applied when scheduling the next delay; the already assigned moment is not recalculated.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Display the current delay - direct script

**Parameters and execution flow:**

- There are no arguments. delay — time in milliseconds.
- The value reflects the profile at the time of the call. The saved var will not be updated later.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Change setting and read limited value - script function

**Parameters and execution flow:**

- setter gets 70000 ms; the permissible maximum is 65535. The example changes the profile setting.
- actual must contain 65535 when the profile is loaded. Getter returns the actual constrained value rather than the original argument 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Distinguish between zero and non-zero delay - scenario class

**Parameters and execution flow:**

- Zero is checked explicitly. This example does not change the profile.
- Zero latency does not mean the operation was completed. For the result of the transaction, check the game objects.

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
