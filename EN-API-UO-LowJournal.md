[Українська](API-UO-LowJournal) · [Русский](RU-API-UO-LowJournal) · [English](EN-API-UO-LowJournal) · [Deutsch](DE-API-UO-LowJournal) · [Français](FR-API-UO-LowJournal) · [Italiano](IT-API-UO-LowJournal) · [Español](ES-API-UO-LowJournal) · [繁體中文](ZH-TW-API-UO-LowJournal) · [日本語](JA-API-UO-LowJournal) · [한국어](KO-API-UO-LowJournal)

# UO.LowJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.LowJournal();
```

Returns the minimum available log index.

## Parameters

There are no parameters.

## Return value
int: -1 when the magazine is empty; otherwise 0 is the index of the newest available record. Journal/GetJournal use zero indexes from new record to old; a positive result InJournal uses a different, single count.

## Behavior

- New messages and cleaning change the boundaries. The order here is Journal(0) from new entry to old entry.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check for entries - direct script

**Parameters and execution flow:**

- A negative bound means an empty buffer.
- If the buffer is not empty, Journal(0) reads a new entry.

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read line at boundary - script function

**Parameters and execution flow:**

- index is passed directly to Journal, without subtracting one.
- The index may shift with incoming messages; The buffer is not frozen between calls.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read Current Log Range - Script Class

**Parameters and execution flow:**

- LowJournal and HighJournal form the boundaries of the indices. It's not the number of lines; log contents may change between calls.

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```
