[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.StartScript(object? arg0);
```

## Parameters

## Return value

int: number of active runs since the accepted run; 65535 (0xFFFF) = startup error. This is not the index of the new script, nor is it a bool, nor is it the result of completion.

## Behavior

- Running and paused launches are taken into account; those completed and having received a cancellation request are excluded. A running script usually takes into account itself. Simply loading the IDE tab is not considered a launch.
- Indexes are the current positions in startup order. Starting/stopping scripts can shift positions. Different calls do not form a common atomic snapshot; re-read the list before the next control command.
- GetScriptsList gives the indices, GetScriptsCount the quantity, GetScriptState the three-state code. Don't substitute one for the other or treat any non-null result as true.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. First call and result - direct script

**Parameters and execution flow:**

- Run the given C#-script. The number 0, where it is passed, denotes the index; empty parentheses mean no arguments. The text Print is an example message only.
- Before the examples, separately create the specified Worker.csx files. An invalid/inaccessible path, an inappropriate Main, a disabled C#, or a parallel run disabled will result in a failure. If the previous run is still stopped, a delayed retry is possible; accepting the start does not mean completion. A short script may finish before reading the returned quantity.
- int: number of active runs since the accepted run; 65535 (0xFFFF) = startup error. This is not the index of the new script, nor is it a bool, nor is it the result of completion.
- Mandatory ScriptPath is a string. The relative path starts in the AutoLoad folder of this client; absolute path is acceptable. Enclose paths with spaces in quotes. You need .csx with a top-level code or a regular .cs/.csproj with a supported entry point C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Use in a loop or condition - script function

**Parameters and execution flow:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), where it is used, waits 250 milliseconds.
- Before the examples, separately create the specified Worker.csx files. An invalid/inaccessible path, an inappropriate Main, a disabled C#, or a parallel run disabled will result in a failure. If the previous run is still stopped, a delayed retry is possible; accepting the start does not mean completion. A short script may finish before reading the returned quantity.
- int: number of active runs since the accepted run; 65535 (0xFFFF) = startup error. This is not the index of the new script, nor is it a bool, nor is it the result of completion.
- Mandatory ScriptPath is a string. The relative path starts in the AutoLoad folder of this client; absolute path is acceptable. Enclose paths with spaces in quotes. You need .csx with a top-level code or a regular .cs/.csproj with a supported entry point C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Below Main is the entire function. Its parameters and result are explained separately from the API-command it calls.
- TryStartCSharp compares the result with 65535 and returns true/false. It does not wait for completion and does not turn the quantity into an index.
- int: number of active runs since the accepted run; 65535 (0xFFFF) = startup error. This is not the index of the new script, nor is it a bool, nor is it the result of completion.
- Mandatory ScriptPath is a string. The relative path starts in the AutoLoad folder of this client; absolute path is acceptable. Enclose paths with spaces in quotes. You need .csx with a top-level code or a regular .cs/.csproj with a supported entry point C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
