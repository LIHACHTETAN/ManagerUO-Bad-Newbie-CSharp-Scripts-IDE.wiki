[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

Reads the text of one page of the last opened book.

## Parameters

- `Page` — Page number from 1, not a serial book. The upper limit is the number of pages reported by the server.

## Return value

string — page lines separated by a newline character, without empty lines at the end. An empty string is also returned if the workbook is not open, the page has not yet been received, or the number is incorrect. This is not an indication that the page exists or is writable.

## Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
