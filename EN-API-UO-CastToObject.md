[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Places a waiting object target and sends a spell by name or numeric ID.

## Parameters

- `SpellName` - string with the name of the spell, including underscore instead of a space, or numeric ID for bridge.Cast.
- `ObjID` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

## Return value

int/boolean result 1 — the client accepted the Cast request; 0 — request rejected. The success of the spell is not confirmed by the server.

## Behavior

- The string form goes through CastAtTarget; the numeric form puts WaitTargetObject, then bridge.Cast. If Cast fails, the pending target is canceled. Upon acceptance, ticksSpell is updated.
- Bridge rejects non-positive spellId, no connection and dead character. The timer marks the sending, not the end of the cast; the result of the impact on the object depends on the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Treat yourself - direct script

**Parameters and execution flow:**

- Heal makes self the target of the next server cursor.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. Numeric ID - script function

**Parameters and execution flow:**

- The numeric form passes ID 4 to the client; 1 means sending a request.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Check Selected Object - Script Class

**Parameters and execution flow:**

- Local existence check helps avoid using a missing lasttarget.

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
