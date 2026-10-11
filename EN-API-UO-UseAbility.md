[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.UseAbility(object? arg0);
```

Requests the ability available to the current weapon.

## Parameters

- `abilityName` — Ability name or int ID 1..AbilityData.Abilities.Length. Names are normalized: only letters/numbers are stored and compared in upper case. Numeric text means ID.
- `abilityId` — Ability name or int ID 1..AbilityData.Abilities.Length. Names are normalized: only letters/numbers are stored and compared in upper case. Numeric text means ID.

## Return value

Numeric flag int: 1 - ID matches the current Player's primary/secondary ability and the corresponding GameActions is called; 0 - no Player, unknown ID/name or ability does not belong to the current weapon.

## Behavior

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then calls UsePrimaryAbility or UseSecondaryAbility.
- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID are read GetWeaponAbilities, active name is GetActiveAbility.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the ability available to the current weapon.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then calls UsePrimaryAbility or UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID are read GetWeaponAbilities, active name is GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
