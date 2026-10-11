[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.Inj2EUO(object? arg0);
```

Encodes the 32-bit number serial with the letters A..Z for EasyUO.

## Parameters

- `serialValue` — Number through NumberConversions.ToInt, then unsigned uint with bits preserved. For an alias, first get GetSerial/Hex2Int.

## Return value

string — regular base digits 26 with A=0..Z=25. Zero gives "A". This is not a hex or an object name.

## Behavior

- The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.
- EUO2Inj does the reverse conversion to a hex string. Encoding does not create an object and does not request it from the client.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Encodes the 32-bit number serial with the letters A..Z for EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- The algorithm inserts the letter A + value % 26 on the left and divides uint by 26 to zero. This is the project's own conversion, not Excel A1 column number.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- EUO2Inj does the reverse conversion to a hex string. Encoding does not create an object and does not request it from the client.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
