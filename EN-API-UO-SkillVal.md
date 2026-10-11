[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Reads the legacy value of a skill or its mode/growth.

## Parameters

- `variant` - Optional int: 0 - effective value (default), 1 - base value, 2 - increase in the base value from the first reading of this skill in runtime, 3 - blocking mode.
- `skillName` — Name from the runtime dictionary skillNameToSkillId, for example "Mining". Case is not important, but spaces are not trimmed and _ is not replaced. The numeric text in this legacy function is not an index; unknown name displays a message and gives 0.
- `skill` — Name from the runtime dictionary skillNameToSkillId, for example "Mining". Case is not important, but spaces are not trimmed and _ is not replaced. The numeric text in this legacy function is not an index; unknown name displays a message and gives 0.

## Return value

int: options 0/1/2 - tenths of skill points (951 = 95.1); option 3 - mode 0/1/2 or -1 if there is no Player/skill. Unknown name/variant yields 0. Option 2 can be negative if base is lower than the saved baseline runtime, including in the absence of Player and base=0. This is not bool.

## Behavior

- Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point for future growth variant=2.
- An incorrect variant displays a message and gives 0, but the baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with double glasses and have a different scale.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the legacy value of a skill or its mode/growth.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point for future growth variant=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- An incorrect variant displays a message and gives 0, but the baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with double glasses and have a different scale.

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
