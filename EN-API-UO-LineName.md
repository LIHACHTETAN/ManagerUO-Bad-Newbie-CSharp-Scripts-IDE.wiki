[Українська](API-UO-LineName) · [Русский](RU-API-UO-LineName) · [English](EN-API-UO-LineName) · [Deutsch](DE-API-UO-LineName) · [Français](FR-API-UO-LineName) · [Italiano](IT-API-UO-LineName) · [Español](ES-API-UO-LineName) · [繁體中文](ZH-TW-API-UO-LineName) · [日本語](JA-API-UO-LineName) · [한국어](KO-API-UO-LineName)

# UO.LineName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.LineName();
```

Returns the author name of the selected journal entry.

## Parameters

There are no parameters.

## Return value

string — the name of the author of the selected entry, for example System or the name of the character; empty string with no selection/no name. A name does not guarantee a character's uniqueness.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run a search and select the newest row. Null/empty values ​​may be valid data; consider the search result.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read field after search - direct script

**Parameters and execution flow:**

- notice — an example of the searched text. Getter is called without parameters only after a successful search.
- string — the name of the author of the selected entry, for example System or the name of the character; empty string with no selection/no name. A name does not guarantee a character's uniqueness.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read field of a specific line - script function

**Parameters and execution flow:**

- Journal(0) selects a new entry. index and value are read before Print.
- The index check allows you to distinguish between the absence of a record and a valid null or empty field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Save Field Before Next Lookup - Script Class

**Parameters and execution flow:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved var does not change with new searches, cleanups, or messages.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
