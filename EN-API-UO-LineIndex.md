[Українська](API-UO-LineIndex) · [Русский](RU-API-UO-LineIndex) · [English](EN-API-UO-LineIndex) · [Deutsch](DE-API-UO-LineIndex) · [Français](FR-API-UO-LineIndex) · [Italiano](IT-API-UO-LineIndex) · [Español](ES-API-UO-LineIndex) · [繁體中文](ZH-TW-API-UO-LineIndex) · [日本語](JA-API-UO-LineIndex) · [한국어](KO-API-UO-LineIndex)

# UO.LineIndex

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.LineIndex();
```

Returns the current index of the selected entry, if it is still stored in the log.

## Parameters

There are no parameters.

## Return value

int is the current index from 0 (newest row). -1 means that there is no choice or the selected entry has already been deleted/preempted. This is not the result of InJournal: 1 does not need to be subtracted from the index.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The index is recalculated based on the identity of the record. New messages increase it. The old stored index is not constant ID; for text, GetFoundedText is safer.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Index of the found record - direct script

**Parameters and execution flow:**

- Getter without arguments reads the current script's selection. 0 — new line, -1 — no line in the current buffer.
- The text is taken from the saved entry so that new messages do not replace it.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check Forward Read - Script Function

**Parameters and execution flow:**

- Journal(0) selects the last entry; the check excludes an empty log.
- Empty text is allowed for a valid entry.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Update Index After Waiting - Script Class

**Parameters and execution flow:**

- Waiting 100 ms allows new messages to arrive. after finds the same entry again.
- after may increase or become -1 when removed; GetFoundedText still contains the saved text.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
