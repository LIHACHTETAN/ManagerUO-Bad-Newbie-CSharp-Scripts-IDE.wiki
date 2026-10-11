[Українська](API-UO-GetScriptName) · [Русский](RU-API-UO-GetScriptName) · [English](EN-API-UO-GetScriptName) · [Deutsch](DE-API-UO-GetScriptName) · [Français](FR-API-UO-GetScriptName) · [Italiano](IT-API-UO-GetScriptName) · [Español](ES-API-UO-GetScriptName) · [繁體中文](ZH-TW-API-UO-GetScriptName) · [日本語](JA-API-UO-GetScriptName) · [한국어](KO-API-UO-GetScriptName)

# UO.GetScriptName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetScriptName(object? arg0);
```

Reads the display name of the active run.

## Parameters

- `ScriptIndex` - Mandatory ScriptIndex - integer, index from zero from fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

## Return value

string: display name or "" if there is no index. An existing launch can also have its name explicitly set to the empty string.

## Behavior

- Running and paused launches are taken into account; those completed and having received a cancellation request are excluded. A running script usually takes into account itself. Simply loading the IDE tab is not considered a launch.
- Indexes are the current positions in startup order. Starting/stopping scripts can shift positions. Different calls do not form a common atomic snapshot; re-read the list before the next control command.
- GetScriptsList gives the indices, GetScriptsCount the quantity, GetScriptState the three-state code. Don't substitute one for the other or treat any non-null result as true.
- ScriptIndex=0 - the first current launch, not necessarily calling the script. SetScriptName changes the display name without renaming the file.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. First call and result - direct script

**Parameters and execution flow:**

- Run the given C#-script. The number 0, where it is passed, denotes the index; empty parentheses mean no arguments. The text Print is an example message only.
- ScriptIndex=0 - the first current launch, not necessarily calling the script. SetScriptName changes the display name without renaming the file.
- string: display name or "" if there is no index. An existing launch can also have its name explicitly set to the empty string.
- Mandatory ScriptIndex is an integer, index from zero from the fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

### 2. Use in a loop or condition - script function

**Parameters and execution flow:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), where it is used, waits 250 milliseconds.
- ScriptIndex=0 - the first current launch, not necessarily calling the script. SetScriptName changes the display name without renaming the file.
- string: display name or "" if there is no index. An existing launch can also have its name explicitly set to the empty string.
- Mandatory ScriptIndex is an integer, index from zero from the fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Below Main is the entire function. Its parameters and result are explained separately from the API-command it calls.
- DescribeScript checks the status and concatenates the name with the path. Pausing between calls is possible; "missing" is the value of our function, not the result of GetScriptName.
- string: display name or "" if there is no index. An existing launch can also have its name explicitly set to the empty string.
- Mandatory ScriptIndex is an integer, index from zero from the fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
