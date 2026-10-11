[Українська](API-UO-EUO2Inj) · [Русский](RU-API-UO-EUO2Inj) · [English](EN-API-UO-EUO2Inj) · [Deutsch](DE-API-UO-EUO2Inj) · [Français](FR-API-UO-EUO2Inj) · [Italiano](IT-API-UO-EUO2Inj) · [Español](ES-API-UO-EUO2Inj) · [繁體中文](ZH-TW-API-UO-EUO2Inj) · [日本語](JA-API-UO-EUO2Inj) · [한국어](KO-API-UO-EUO2Inj)

# UO.EUO2Inj

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.EUO2Inj(object? arg0);
```

Decodes the EasyUO literal notation in radix 26 with A=0.

## Parameters

- `easyValue` — EasyUO string/value. Letters are converted to upper case; non-letter characters are skipped.

## Return value

string is the hex-string of the Injection of the resulting serial.

## Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. The empty string and the string without letters give 0. Doesn't look for any objects in the world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Single letter value - direct script

**Parameters and execution flow:**

- B encodes the number 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

### 2. Non-letter characters - script function

**Parameters and execution flow:**

- Case is not important; The hyphen and exclamation mark are skipped.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Null Entry - Script Class

**Parameters and execution flow:**

- A codes zero; the result does not indicate the object found.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
