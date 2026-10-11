[Українська](API-UO-GetGumpButtonsDescription) · [Русский](RU-API-UO-GetGumpButtonsDescription) · [English](EN-API-UO-GetGumpButtonsDescription) · [Deutsch](DE-API-UO-GetGumpButtonsDescription) · [Français](FR-API-UO-GetGumpButtonsDescription) · [Italiano](IT-API-UO-GetGumpButtonsDescription) · [Español](ES-API-UO-GetGumpButtonsDescription) · [繁體中文](ZH-TW-API-UO-GetGumpButtonsDescription) · [日本語](JA-API-UO-GetGumpButtonsDescription) · [한국어](KO-API-UO-GetGumpButtonsDescription)

# UO.GetGumpButtonsDescription

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetGumpButtonsDescription(object? arg0);
```

Returns descriptions of regular server gump buttons.

## Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

## Return value

Array<string> - descriptions of regular buttons. [] - invalid index or no matching elements. The row index starts with 0; it is not a ID control.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Each line contains ButtonID, action, toPage and graphics. Radio buttons are not regular answer buttons.
- When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning the array.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read first line - direct script

**Parameters and execution flow:**

- 0 — window index. ArrayLength checks for the presence of a line before calling lines[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Traverse all lines without auto window - script function

**Parameters and execution flow:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still prints strings.
- i is the array index; Take ID of the desired button/switch from the corresponding description.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read Last Open Server Window Data - Script Class

**Parameters and execution flow:**

- The count is converted to the index of the last window. The data is read from the loaded server gump; local windows are not included here.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
