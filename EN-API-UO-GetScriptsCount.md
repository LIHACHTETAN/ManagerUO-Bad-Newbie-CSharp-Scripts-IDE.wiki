[Українська](API-UO-GetScriptsCount) · [Русский](RU-API-UO-GetScriptsCount) · [English](EN-API-UO-GetScriptsCount) · [Deutsch](DE-API-UO-GetScriptsCount) · [Français](FR-API-UO-GetScriptsCount) · [Italiano](IT-API-UO-GetScriptsCount) · [Español](ES-API-UO-GetScriptsCount) · [繁體中文](ZH-TW-API-UO-GetScriptsCount) · [日本語](JA-API-UO-GetScriptsCount) · [한국어](KO-API-UO-GetScriptsCount)

# UO.GetScriptsCount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetScriptsCount();
```

Counts active runs in this client.

## Parameters

There are no parameters.

## Return value

int >= 0: number of active runs, including paused ones. This is a quantity, not a bool or a script index.

## Behavior

- Running and paused launches are taken into account; those completed and having received a cancellation request are excluded. A running script usually takes into account itself. Simply loading the IDE tab is not considered a launch.
- Indexes are the current positions in startup order. Starting/stopping scripts can shift positions. Different calls do not form a common atomic snapshot; re-read the list before the next control command.
- GetScriptsList gives the indices, GetScriptsCount the quantity, GetScriptState the three-state code. Don't substitute one for the other or treat any non-null result as true.
- There are no arguments. Counting does not sort the list and does not change the state of runs.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. First call and result - direct script

**Parameters and execution flow:**

- Run the given C#-script. The number 0, where it is passed, denotes the index; empty parentheses mean no arguments. The text Print is an example message only.
- There are no arguments. Counting does not sort the list and does not change the state of runs.
- int >= 0: number of active runs, including paused ones. This is a quantity, not a bool or a script index.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

### 2. Use in a loop or condition - script function

**Parameters and execution flow:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), where it is used, waits 250 milliseconds.
- There are no arguments. Counting does not sort the list and does not change the state of runs.
- int >= 0: number of active runs, including paused ones. This is a quantity, not a bool or a script index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Below Main is the entire function. Its parameters and result are explained separately from the API-command it calls.
- HasOtherScripts compares the count with 1: The calling script typically occupies one entry. Unlike GetScriptsCount, the helper function returns true/false.
- int >= 0: number of active runs, including paused ones. This is a quantity, not a bool or a script index.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
