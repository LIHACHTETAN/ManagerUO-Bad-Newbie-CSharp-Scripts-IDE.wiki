[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.Int2Hex(object? arg0);
```

Formats an int as a hexadecimal serial string.

## Parameters

- `value` — int or numeric/hex text; double is truncated to zero with an overflow check. The object alias cannot be found.

## Return value

string "0xXXXXXXXX": eight hex digits, all 32 int bits. A negative value is represented in two's complement.

## Behavior

- NumberConversions.ToInt performs the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not checking for the existence of serial.
- To represent a number, conversion is sufficient; the presence of the object is checked by UO.Exists separately.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Formats an int as a hexadecimal serial string.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- NumberConversions.ToInt performs the conversion, then ToHex uses the X8 format. For example -1 gives "0xFFFFFFFF". Invalid numeric text causes an error; this is not checking for the existence of serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- To represent a number, conversion is sufficient; the presence of the object is checked by UO.Exists separately.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
