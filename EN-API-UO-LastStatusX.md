[Українська](API-UO-LastStatusX) · [Русский](RU-API-UO-LastStatusX) · [English](EN-API-UO-LastStatusX) · [Deutsch](DE-API-UO-LastStatusX) · [Français](FR-API-UO-LastStatusX) · [Italiano](IT-API-UO-LastStatusX) · [Español](ES-API-UO-LastStatusX) · [繁體中文](ZH-TW-API-UO-LastStatusX) · [日本語](JA-API-UO-LastStatusX) · [한국어](KO-API-UO-LastStatusX)

# UO.LastStatusX

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.LastStatusX();
```

Returns the stored X coordinate of the last accepted status object.

## Parameters

There are no parameters.

## Return value

int is the saved X coordinate, not a status window pixel and not a bool. Before the first status or after clearing the world - 0; the coordinate 0 itself is also admissible. Check UO.LastStatus() to distinguish between missing entries.

## Behavior

- No parameters. Reading does not send packets, open a window, or wait for a response. UO.GetStatus(id), RequestStats and UpdateObject only request data: sending does not change LastStatus.
- The accepted package 0x11 stores serial and client-known X/Y together in World for all scripts. An unknown/destroyed object and an incomplete base package do not replace the entry. Subsequent packages of other objects may replace it.
- X/Y is a snapshot of the Entity at the time of receipt, not the current position. For mobile these are world cells; for an item inside a container, this could be the coordinates of the contents. The status packet itself does not transmit X/Y. Moving/removing an object after reception does not change the image; World.Clear resets it. For the current coordinates of an existing object, use GetX/GetY.
- Individual calls do not form an atomic snapshot; the server can update the record between them. The equality serial does not prove a new answer specifically to your query. laststatus without parentheses is a live built-in value if the script has not overridden it with a variable; UO.LastStatus() is a registered function.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read last value - direct script

**Parameters and execution flow:**

- The value is read once. For serial, HEX preserves convenient hexadecimal notation; for the coordinate Convert.ToString prints the number. The call does not select an object.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Query status and read known data - script function

**Parameters and execution flow:**

- subject - serial self. 500 - pause in milliseconds, chosen for example only. It does not guarantee an answer: the current record is shown, which could remain old or belong to another object.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper ReadSavedStatus - Script Class

**Parameters and execution flow:**

- expectedId - serial, saved in Main. The helper is fully defined below; -1 means that the selected entry no longer exists and is not the result of the command itself. Before/after checking reduces the risk of mixing objects, but does not guarantee atomicity when updating the same serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
