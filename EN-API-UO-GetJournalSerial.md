[Українська](API-UO-GetJournalSerial) · [Русский](RU-API-UO-GetJournalSerial) · [English](EN-API-UO-GetJournalSerial) · [Deutsch](DE-API-UO-GetJournalSerial) · [Français](FR-API-UO-GetJournalSerial) · [Italiano](IT-API-UO-GetJournalSerial) · [Español](ES-API-UO-GetJournalSerial) · [繁體中文](ZH-TW-API-UO-GetJournalSerial) · [日本語](JA-API-UO-GetJournalSerial) · [한국어](KO-API-UO-GetJournalSerial)

# UO.GetJournalSerial

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetJournalSerial(object? arg0);
```

Reads the serial field of a row at the current index without changing the selected entry.

## Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

## Return value

string — author's serial as 0x00001234; if the index 0x00000000 is incorrect.

## Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. New record field - direct script

**Parameters and execution flow:**

- 0 is the index of the new line. The presence of a buffer is checked.
- string — author's serial as 0x00001234; if the index 0x00000000 is incorrect.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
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
        var value = UO.GetJournalSerial(1);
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
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
