[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetActiveAbility();
```

Reads the name of your character's activated combat ability.

## Parameters

There are no parameters.

## Return value

string is the English name of the activated ability, for example Armor Ignore. String "0" if no ability is activated or character is missing. This is not an int 0, nor a ID ability, nor is it a confirmation of a successful hit.

## Behavior

- The PrimaryAbility/SecondaryAbility flags of the current character are read. If both are active, the primary ability is chosen. The activity flag is removed from the number before the name is searched.
- Data is read locally; the getter itself does not activate the ability and does not consume mana. After the attack, the server can remove the activation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Show active ability - direct script

**Parameters and execution flow:**

- There are no arguments; the character of the current client is read.
- If there is no activation, the string 0 is printed.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Activate a primary ability only if there is no active one - script function

**Parameters and execution flow:**

- The comparison is made with the string 0. UsePrimaryAbility is called separately.
- This is an activation request, not proof of a successful strike. Availability depends on weapons and server rules.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Convert Name to ID Abilities - Script Class

**Parameters and execution flow:**

- GetAbilityID receives the name returned by the getter.
- ID ability is not a serial weapon or character. First, the absence of an active ability is ruled out.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
