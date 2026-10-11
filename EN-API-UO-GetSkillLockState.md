[Українська](API-UO-GetSkillLockState) · [Русский](RU-API-UO-GetSkillLockState) · [English](EN-API-UO-GetSkillLockState) · [Deutsch](DE-API-UO-GetSkillLockState) · [Français](FR-API-UO-GetSkillLockState) · [Italiano](IT-API-UO-GetSkillLockState) · [Español](ES-API-UO-GetSkillLockState) · [繁體中文](ZH-TW-API-UO-GetSkillLockState) · [日本語](JA-API-UO-GetSkillLockState) · [한국어](KO-API-UO-GetSkillLockState)

# UO.GetSkillLockState

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetSkillLockState(object? arg0);
```

Reads the local skill change mode.

## Parameters

- `SkillName` - Required skill: a name from the client data, such as "Mining" or "Animal Lore", or a decimal index from 0 to Skills.Length−1, number or string. The case of the name is not important, trailing spaces are removed, _ is replaced with a space. The index is not the ID of the subject or the index from 1. A number string always means an index.

## Return value

int: 0 — increase, 1 — decrease, 2 — blocking. This is a mode code, not true/false. For an unknown skill or missing character, −1 is returned.

## Behavior

- Reading is performed via Invoke on the game thread based on the data already received; network packets are not sent. The skill is not used or trained. Two requests - two separate snapshots.
- Required skill: a name from the client data, such as "Mining" or "Animal Lore", or a decimal index from 0 to Skills.Length−1, number or string. The case of the name is not important, trailing spaces are removed, _ is replaced with a space. The index is not the ID of the subject or the index from 1. A number string always means an index.
- ExecuteClientApiCompatibility selects the command branch. Text reads the skill selector, Arg reads the numeric numbers and modes. An unconvertible argument may fail the call with a conversion error.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read and output - direct script

**Parameters and execution flow:**

- In the example, selector and, when recording, mode are explicitly specified. The first line selects a skill by name or a characteristic by number. Print only prints the result.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

### 2. Apply in condition or comparison - script function

**Parameters and execution flow:**

- The threshold 95.1 and modes 0/1/2 are given as an example. −1 is checked before changing mode. After writing, only the local copy is read; it's not waiting for the server to respond.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All the helper code is given below Main. selector selects a skill/characteristic, mode sets the recording mode. ReadValue/ReadMode return the original number; ApplyMode checks the arguments, performs the action, and does not return a value. UO.Wait(1000) in the reading example separates two pictures.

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
