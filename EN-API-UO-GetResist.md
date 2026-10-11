[Українська](API-UO-GetResist) · [Русский](RU-API-UO-GetResist) · [English](EN-API-UO-GetResist) · [Deutsch](DE-API-UO-GetResist) · [Français](FR-API-UO-GetResist) · [Italiano](IT-API-UO-GetResist) · [Español](ES-API-UO-GetResist) · [繁體中文](ZH-TW-API-UO-GetResist) · [日本語](JA-API-UO-GetResist) · [한국어](KO-API-UO-GetResist)

# UO.GetResist

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetResist(object? arg0);
```

Reads one of your character's resistances using a numeric or string selector.

## Parameters

- `resistance` — resistance is required. Numbers: 0=physical, 1=fire, 2=cold, 3=poison, 4=energy. Lines: physical/phys/armor, fire, cold, poison, energy. Case and trailing spaces are ignored. There is no serial, type, hue, target cursor or second argument.

## Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

## Behavior

- GetResistance first distinguishes the value type: the strings "1" and "0" are unknown names, give 0 and are not numeric selectors. A non-string double discards the fraction to zero: 1.9 -> fire, -0.9 -> physical. true=1 selects fire, false=0 selects physical; Array/null is also converted to 0. Use an explicit integer or a valid name. The names AddObject are not allowed.
- GetResistance selects exactly one bridge field. Unknown numbers/names give int 0 without reading the field. The command does not remove five values ​​atomically and does not change the resistance.
- PhysicalResistance - server armor/status field: the classic server can transmit armor rating, and rules with resistances can transmit physical resistance. API does not convert from one to the other and does not calculate the percentage of damage reduction. Armor and physical aliases read the same field.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Invoke reads on the game stream with the ability to cancel the wait by script. Does not query status, does not open target, does not send a packet, does not change the characteristic and does not add delay.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Select by name with different case - direct script

**Parameters and execution flow:**

- resistance=" FiRe " selects fire after removing trailing spaces and is case insensitive. value remains a signed number; the sight does not appear.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

### 2. Compare numeric and string selectors - script function

**Parameters and execution flow:**

- 2 selects cold; "poison" - poison. These are selectors, not serial. Comparing two snapshots returns bool; Poison Resistance does not tell whether a character is poisoned.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.
- selector is passed from the function to GetResist without changes; the example uses "fire". The function checks for the presence of Player, but does not validate the arbitrary selector and does not confirm the freshness of the status. Use the selector from the list above.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
