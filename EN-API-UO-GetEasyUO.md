[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetEasyUO(object? arg0);
```

Reads a string from the user's Windows registry EasyUO.

## Parameters

- `number` is the int/value to be converted by NumberConversions.ToInt. Forms the decimal name registry value.

## Return value

string — value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is checked. If the key/value is missing or outside of Windows, an empty string is returned.

## Behavior

- Reading does not create a key or access the game world. The legacy registry interface is different from GetGlobal. System registry access error may spread; there is no separate catch in bridge.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read entry 1 - direct script

**Parameters and execution flow:**

- The name is read first 1, then *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. Check for empty result - script function

**Parameters and execution flow:**

- An empty string can be no value or stored empty text.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Saved number - script class

**Parameters and execution flow:**

- The number determines the registry value, not the serial of the object.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
