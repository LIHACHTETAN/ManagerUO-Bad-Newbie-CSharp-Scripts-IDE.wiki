[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Changes the text of a line; a separate one-argument form specifies the lower bound of the search.

## Parameters

- `index` — For form (index,text): current index from 0, where 0 is new line. For the form (index): the number of old lines to be skipped from the beginning of the internal buffer, not the Journal index; 0 removes the restriction. The negative one-argument bound is limited to 0.
- `StringIndex` — Name of the index in compatible two-argument logging: the current Journal index from 0.
- `text` — New text of an existing line, including a blank line. Required in text replacement form.
- `Text` — Same text value in compatible registration.

## Return value

void - no return value. If the index is invalid, the two-argument form does not change anything. The one-argument form does not change the text.

## Behavior

- The replacement is local, nothing is sent to the server. Author/time fields are preserved. An already selected text snapshot remains the same until the Journal or search is repeated.
- One-argument bound is a deprecated extension: the number of old lines in the current buffer; when records are ousted/deleted, its meaning shifts. For a reliable boundary between actions, use InJournalBetweenTimes with Now().

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Mark last line - direct script

**Parameters and execution flow:**

- 0 — new line; the second argument is its new full text.
- This changes the local buffer. Between reading and writing, new messages may arrive; the index is not constant ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Replace text with empty string - script function

**Parameters and execution flow:**

- An empty line replaces the text, but does not remove the entry or its author.
- Invalid index is skipped. exists can be true even with text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Remove Search Restriction - Script Class

**Parameters and execution flow:**

- One argument 0 means don't skip old lines; this is another form of command.
- Search without restrictions and case insensitive. No text is replaced by this form.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
