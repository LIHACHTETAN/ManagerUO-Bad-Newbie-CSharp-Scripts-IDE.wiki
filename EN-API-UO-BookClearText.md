[Українська](API-UO-BookClearText) · [Русский](RU-API-UO-BookClearText) · [English](EN-API-UO-BookClearText) · [Deutsch](DE-API-UO-BookClearText) · [Français](FR-API-UO-BookClearText) · [Italiano](IT-API-UO-BookClearText) · [Español](ES-API-UO-BookClearText) · [繁體中文](ZH-TW-API-UO-BookClearText) · [日本語](JA-API-UO-BookClearText) · [한국어](KO-API-UO-BookClearText)

# UO.BookClearText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.BookClearText();
```

Removes text from all pages of an open editable book, preserving the title and author.

## Parameters

There are no parameters.

## Return value

void - no value. This is a write request, not true/false or a server confirmation. The server may prohibit editing.

## Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.
- BookClearText sends empty text for each page. This destroys the previous text of the book; use on your edited copy. The title and author remain the same.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
UO.BookClearText();
```

### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```
