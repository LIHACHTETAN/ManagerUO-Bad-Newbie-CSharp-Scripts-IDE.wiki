[Українська](API-UO-CharTitle) · [Русский](RU-API-UO-CharTitle) · [English](EN-API-UO-CharTitle) · [Deutsch](DE-API-UO-CharTitle) · [Français](FR-API-UO-CharTitle) · [Italiano](IT-API-UO-CharTitle) · [Español](ES-API-UO-CharTitle) · [繁體中文](ZH-TW-API-UO-CharTitle) · [日本語](JA-API-UO-CharTitle) · [한국어](KO-API-UO-CharTitle)

# UO.CharTitle

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.CharTitle();
```

Reads the character's title.

## Parameters

There are no parameters.

## Return value

string is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial or a profile path. The game name/title is not translated by language IDE.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Show text after login - direct script

**Parameters and execution flow:**

- There are no parameters: self is read.
- The empty string is handled explicitly; this is not the text "0".

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Add text to log message - script function

**Parameters and execution flow:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; Convert.ToString is not needed for this result.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

### 3. Compare two snapshots - scenario class

**Parameters and execution flow:**

- Both calls refer to self; UO.Wait sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
