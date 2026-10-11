[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.CastAbility(object? arg0);
```

Toggles the currently selected ability of the current weapon via UseAbility: Calling an already selected ability again deselects it.

## Parameters

- `abilityName` — Ability name or number string resolved by ResolveClassicUOAbilityId; the unknown value gives 0.
- `abilityId` - int from 1 to directory length AbilityData.Abilities; the ability must match the current character's primary or secondary.

## Return value

int 1 — the client called the current primary/secondary ability; 0 - no character, unknown ID or the ability does not match the current weapon.

## Behavior

- 1 describes the acceptance of a client request, rather than a successful hit or write-off of resources by the server. ID, which is not the current primary/secondary ability, returns 0 even if it is in the directory.
- GameActions.UsePrimaryAbility/UseSecondaryAbility check the 0x80 bit. When the bit is off, deselect the other option and send the selected ability; when already enabled, send ID 0 to disable. Then the bit is switched. Returning 1 confirms the call to this client branch, including shutdown.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Resolve Ability Name - Direct Script

**Parameters and execution flow:**

- Availability in the catalog is separate from weapon matching.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Call by name - script function

**Parameters and execution flow:**

- The name resolves to ID and is checked against the current weapon.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Invalid ID - script class

**Parameters and execution flow:**

- Zero is outside the directory and returns 0 without activation.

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
