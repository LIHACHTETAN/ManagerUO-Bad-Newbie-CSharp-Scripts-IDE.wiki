[Українська](API-UO-GetJournal) · [Русский](RU-API-UO-GetJournal) · [English](EN-API-UO-GetJournal) · [Deutsch](DE-API-UO-GetJournal) · [Français](FR-API-UO-GetJournal) · [Italiano](IT-API-UO-GetJournal) · [Español](ES-API-UO-GetJournal) · [繁體中文](ZH-TW-API-UO-GetJournal) · [日本語](JA-API-UO-GetJournal) · [한국어](KO-API-UO-GetJournal)

# UO.GetJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetJournal(object? arg0);
```

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.

## Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.
- `StringIndex` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

## Return value

string — text of the line, or an empty line if the index is incorrect/the journal is empty. An existing row can also have empty text: after reading, LineIndex >= 0 confirms that the entry has been selected. It's not the number of lines.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Direct reading resets ID alternatives; GetFoundedTextID/FoundedParamId is followed by 0. Journal itself does not recalculate LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. The last line and its author is a direct script

**Parameters and execution flow:**

- 0 is the newest line. First, the text and author are read, then the result is displayed.
- Print can add a message; the saved text/author refers to the previously selected entry.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

### 2. The previous line, if it exists, is a script function

**Parameters and execution flow:**

- 1 is the previous entry, HighJournal is the maximum available index.
- The log may change between calls. For data of a row already found, use GetFoundedText.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Distinguish empty text from no string - script class

**Parameters and execution flow:**

- LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 by itself does not mean this.
- Store the test result until the diagnostic output is added to the log.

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
