[Українська](API-UO-GetAbilityName) · [Русский](RU-API-UO-GetAbilityName) · [English](EN-API-UO-GetAbilityName) · [Deutsch](DE-API-UO-GetAbilityName) · [Français](FR-API-UO-GetAbilityName) · [Italiano](IT-API-UO-GetAbilityName) · [Español](ES-API-UO-GetAbilityName) · [繁體中文](ZH-TW-API-UO-GetAbilityName) · [日本語](JA-API-UO-GetAbilityName) · [한국어](KO-API-UO-GetAbilityName)

# UO.GetAbilityName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetAbilityName(object? arg0);
```

Returns the name of a weapon's ability from its ID directory.

## Parameters

- `abilityId` - int: indexing ID starts with 1; bridge reads AbilityData.Abilities[abilityId-1].

## Return value

string directory name. For ID less than 1 or greater than the directory length, an empty string is returned.

## Behavior

- The reading is local and does not activate the ability. ID of the catalog does not mean that the ability is present in the current weapon.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. First name - direct script

**Parameters and execution flow:**

- ID 1 matches the first element of the directory.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

### 2. Reverse resolution - script function

**Parameters and execution flow:**

- The name is returned based on ID found by the resolver.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Invalid ID - script class

**Parameters and execution flow:**

- ID 0 returns a string of length 0.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```
