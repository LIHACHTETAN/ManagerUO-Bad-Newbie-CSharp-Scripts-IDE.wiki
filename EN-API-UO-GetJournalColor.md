[Українська](API-UO-GetJournalColor) · [Русский](RU-API-UO-GetJournalColor) · [English](EN-API-UO-GetJournalColor) · [Deutsch](DE-API-UO-GetJournalColor) · [Français](FR-API-UO-GetJournalColor) · [Italiano](IT-API-UO-GetJournalColor) · [Español](ES-API-UO-GetJournalColor) · [繁體中文](ZH-TW-API-UO-GetJournalColor) · [日本語](JA-API-UO-GetJournalColor) · [한국어](KO-API-UO-GetJournalColor)

# UO.GetJournalColor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetJournalColor(object? arg0);
```

Reads the hue field of a row at the current index without changing the selected entry.

## Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

## Return value

string — UO hue like 0x0044; if the index 0x0000 is incorrect. This is not RGB.

## Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. New record field - direct script

**Parameters and execution flow:**

- 0 is the index of the new line. The presence of a buffer is checked.
- string — UO hue like 0x0044; if the index 0x0000 is incorrect. This is not RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Previous Record Field - Script Function

**Parameters and execution flow:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search is not changed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Save value before next action - Script Class

**Parameters and execution flow:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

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
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
