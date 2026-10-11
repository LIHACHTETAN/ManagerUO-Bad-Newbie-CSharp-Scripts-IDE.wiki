[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Outputs a local line to the game window and log with an approximate display of the specified design. Useful for distinguishable script diagnostic messages.

## Parameters

- `TextColor` — Text color in 0xRRGGBB format, not UO hue. The alpha channel is not used. Example 0xFF8800 - orange; the engine selects the closest color from the UO palette.
- `BGColor` - Negative number - default background; non-negative - RGB 0xRRGGBB. The requested background is written to the output of IDE, but a separate colored rectangle behind the line is not drawn in the game window.
- `FontSize` — Requested size in points: the value <= 0 is replaced by 10, then the range 4..72 is applied. The game font number is calculated integer as (size + 1) / 3; There is no exact desktop size in the game window.
- `FontName` — Name of the font to write design information to output IDE. Whitespace around the edges is removed; empty value means Consolas. This command does not load an arbitrary Windows font into the game window.

## Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

## Behavior

- All five arguments are required: Text, TextColor, BGColor, FontSize, FontName. The text is visible locally; in IDE the requested design is additionally saved. The background color and font name are design cues and are not guaranteed to be reproduced exactly. ConColor does not change the explicitly passed RGB.
- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- [UO.Print](EN-API-UO-Print) · [UO.CharPrint](EN-API-UO-CharPrint) · [UO.ClientPrintEx](EN-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](EN-API-UO-AddToSystemJournalEx)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.AddToSystemJournalEx - 1 - direct script

**Parameters and execution flow:**

- Orange message, default background - 1, size 12: this makes the game font 4. Consolas is stored in IDE information. Color may vary from exact RGB due to game palette.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — script function

**Parameters and execution flow:**

- A positive BGColor value of 0x112233 stores the background request in IDE. For FontSize=0 10 is used, empty FontName becomes Consolas. In the game window, the background is not painted over according to this parameter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - scenario class

**Parameters and execution flow:**

- ReportCount is a fully declared procedure. It only reports changes in quantity, selecting green RGB for increasing and red for decreasing. Returns a new quantity for the next comparison; the result belongs to ReportCount, not AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
