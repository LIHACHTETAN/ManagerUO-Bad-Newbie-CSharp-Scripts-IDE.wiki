[Українська](API-UO-UOAMessage) · [Русский](RU-API-UO-UOAMessage) · [English](EN-API-UO-UOAMessage) · [Deutsch](DE-API-UO-UOAMessage) · [Français](FR-API-UO-UOAMessage) · [Italiano](IT-API-UO-UOAMessage) · [Español](ES-API-UO-UOAMessage) · [繁體中文](ZH-TW-API-UO-UOAMessage) · [日本語](JA-API-UO-UOAMessage) · [한국어](KO-API-UO-UOAMessage)

# UO.UOAMessage

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.UOAMessage(object? arg0);
```

Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.

## Parameters

## Return value

void: Does not return text, log index, or true/false. The call performs local output; There is no display confirmation returned.

## Behavior

- Uses state.FontColor of the current runtime, originally 0x03B2. The recording goes through the lower message area and the client log, as well as the IDE output.
- Does not send speech to the server, does not cause a pop-up window, does not send a message to another player. The regular UO.Print has its own color.
- For the color of one message without changing state.FontColor you can use UO.Print(text,color).

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Highlight Inventory Alert - Direct Script

**Parameters and execution flow:**

- 0x0021 — hue index; The final shade depends on the client's hues files. The message is visible locally; it is not spoken by the character.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. General Color Notification Procedure - Script Function

**Parameters and execution flow:**

- Full Notice accepts text and hue. The last set hue remains for the next UOAMessage of this runtime. There is no built-in FontColor() for reading here.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Revert to Known Base Color - Script Class

**Parameters and execution flow:**

- 0x03B2 — initial value FontColor of the new runtime. Finally returns exactly the selected base on normal completion/error handling; it does not restore the unknown previous value.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
