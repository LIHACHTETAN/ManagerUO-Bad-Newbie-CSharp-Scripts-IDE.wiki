[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Checks whether the server has reported the active state of the selected ability/spell. Useful before reactivating a channeled ability. It does not turn on anything, does not cast or select a target.

## Parameters

- `SpellName` - The only required parameter: an English name from the spell catalog or the whole ID. For example, "Confidence" and 402 stand for the same Bushido spell. Case is not important; underscores in the name are replaced with spaces. The number line is also recognized. Do not pass ID character, item type or skill number.

## Return value

int: 1 - the server reported the active state of this ID; 0 - there is no such active state now. In C# check the numerical result: if (UO.IsActiveSpellAbility(402) != 0) { ... }. This is a logical sign, not the number, time or result of the last cast. Unknown name, ID outside 1…65535 and no resulting state also give 0.

## Behavior

- The list updates the server package 0xBF/0x25: enabling adds ID, disabling removes it. Works without a graphics window and without a spell button on the screen. Closing a window saves the state; breaking the connection clears it. Answering 0 does not prove that the character is unable to cast the spell. The server should send this status; This is not a universal check for all buffs. For instant Heal/Recall, such an example does not confirm a successful cast. The spell's duration, remaining mana, availability, and success are not determined by this command.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Checking status using ID - direct script

**Parameters and execution flow:**

- 402 - ID Confidence. The active variable contains either 1 or 0; true here is equivalent to 1. The message describes the received status, not the result of the cast attempt.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Don't Repeat Active Ability - Script Function

**Parameters and execution flow:**

- "Confidence" - the same ID 402. Cast only accepts the name. The request is sent once if there is no active status; it does not guarantee success on the server. Do not run this snippet in a fast loop; the server response may be delayed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Waiting for Acknowledgment with Limit - Script Class

**Parameters and execution flow:**

- spell - name or ID; expected - true to enable, false to disable; timeoutMs — wait limit in milliseconds. Main waits until 500 ms with checks every 25 ms and does not cast anything. The function returns true if there is a match, false otherwise. This is a limited expectation of a local state, not a proof of the reason for its change; actual time may increase if the script is paused or under load.

## Spells / Spells

[Spells/Spells](EN-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
