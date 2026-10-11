[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Resolves the object's name to its serial and formats serial as a hex string.

## Parameters

- `id` - Optional string: standard alias, name AddObject or numeric text (decimal/hex). Without an argument, the serial of the current character is used.

## Return value

string of the form "0x40001234" - a unique serial/ID object, eight hex digits after 0x. The unresolved name is given by "0x00000000". This is not type. Numeric text is formatted even if no such object is loaded; GetSerial does not check Exists by itself.

## Behavior

- Alias ​​names are read from the current script/client state. The stored string serial does not change automatically if the alias subsequently points to another object.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Get ID of your character - direct script

**Parameters and execution flow:**

- There are no parameters, self is selected.
- serial — hex string. The value 0x00000000 means no serial character.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Safely Use Last Name Selected - Script Function

**Parameters and execution flow:**

- id="lasttarget" resolves to serial of the last target.
- Exists checks for the existence of an object, GetName reads its name known to the client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compare Numeric Representations - Script Class

**Parameters and execution flow:**

- id is a string with decimal serial 1073746484.
- The result 0x40001234 shows the formatting. This is an example of a number, it does not create an object and does not guarantee its existence.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
