[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Finds the first signed double/hex number in the string, starting at position.

## Parameters

- `textValue` — Text via ToString. Searches for the first match of the regular expression [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, zero position UTF-16. Limited to 0..text.Length; not index from 1.

## Return value

int is the first 32-bit number recognized. There is no match or the number does not fit - 0; a real zero also gives 0.

## Behavior

- Regex.Match is applied to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.
- A negative start becomes 0, a start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Finds the first signed double/hex number in the string, starting at position.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Regex.Match is applied to Substring(start). If the first match fails to convert TryStr2Int, the next numbers are not searched. The fractional part, such as .5, is not included in the numeric token.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- A negative start becomes 0, a start beyond the end of the line becomes text.Length and the result is 0. The original line does not change.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
