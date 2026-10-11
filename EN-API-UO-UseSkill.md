[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.UseSkill(object? arg0);
```

Asks the server to use the skill by name. Exactly one parameter: skillName. UO.UseSkill("Hiding") tries to hide his own character. If the skill needs a target, select it with the game sight or in advance with a separate command WaitTargetObject.

## Parameters

- `skillName` - Required string - the exact English name of the skill, such as "Hiding", "Anatomy" or "Meditation". Case is not important; spaces and underscores are not automatically corrected. Skill number, serial, self, distance, notoriety, maxZ and wait are not transferred here. [All names](EN-Skill-Catalog).

## Return value

int: 1/true—the client accepted the request; 0/false - unknown name or local failure. This is not a skill success, skill growth, or a sign of stealth. For stealth read Hidden(). You can write if UO.UseSkill("Hiding") { ... } or compare with 1/true. A missing or extra argument is a call error.

## Behavior

- Single form: UO.UseSkill(skillName). There are no second or subsequent parameters. Search, target and wait are performed by other commands.
- Hiding and Meditation do not require another object to be selected. Don't prepare WaitTargetObject for them: the remaining burst may respond to the next outsider's sight.
- Anatomy uses a target cursor. Call UseSkill("Anatomy") and select the character with the mouse. To automatically respond, first execute WaitTargetObject, then UseSkill: this way you won’t miss the server’s quick response.
- UseSkill does not create or clear the target queue. If you have prepared a response, clear it CancelWaitTarget on failure/timeout. Do not run other sighting scenarios at the same time.
- Poisoning, Provocation and other multi-step skills require separate processing of additional targets/tools. One pre-selected object does not complete any skill.
- The name in the dictionary does not guarantee use without a tool. Mining requires a tool; spells are cast by Cast. The rules and success are determined by the server.
- An accepted request updates TicksSkill. The team does not expect stealth, effect, skill increase or queue consumption.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Hide via Hiding - direct script

**Parameters and execution flow:**

- Hiding is the only argument. UO.Wait(1000) gives time to respond; Hidden reads the received flag. Returning 1 from UseSkill does not mean that you have escaped.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomy with a separately prepared target - script function

**Parameters and execution flow:**

- Anatomy is the only parameter UseSkill; mobile refers to WaitTargetObject. ASC converts the hex string GetSerial into a number for range checking. 1500 — milliseconds to wait in the example. Finally clears the remaining queue; see the Anatomy result in the game.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Meditation and Mana Observation - Script Class

**Parameters and execution flow:**

- Meditation is invoked without a purpose. before stores the previous mana, 2000 is the observation period. Mana growth may have other reasons; This is not proof of meditation or a promise of a fixed rate of recovery.

## Skills

[Skills](EN-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
