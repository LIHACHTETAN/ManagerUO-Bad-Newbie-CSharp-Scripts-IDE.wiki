[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetScriptState(object? arg0);
```

Reads the execution status by index.

## Parameters

- `ScriptIndex` - Mandatory ScriptIndex - integer, index from zero from fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

## Return value

int — status code: 0 = no/unknown, 1 = running, 2 = pause. This is not a bool: explicitly compare with 1 or 2.

## Behavior

- Running and paused launches are taken into account; those completed and having received a cancellation request are excluded. A running script usually takes into account itself. Simply loading the IDE tab is not considered a launch.
- Indexes are the current positions in startup order. Starting/stopping scripts can shift positions. Different calls do not form a common atomic snapshot; re-read the list before the next control command.
- GetScriptsList gives the indices, GetScriptsCount the quantity, GetScriptState the three-state code. Don't substitute one for the other or treat any non-null result as true.
- The manual/debug pause and the configured shutdown pause are taken into account. The 1 state does not guarantee that the script is currently consuming CPU or receiving server data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. First call and result - direct script

**Parameters and execution flow:**

- Run the given C#-script. The number 0, where it is passed, denotes the index; empty parentheses mean no arguments. The text Print is an example message only.
- The manual/debug pause and the configured shutdown pause are taken into account. The 1 state does not guarantee that the script is currently consuming CPU or receiving server data.
- int — status code: 0 = no/unknown, 1 = running, 2 = pause. This is not a bool: explicitly compare with 1 or 2.
- Mandatory ScriptIndex is an integer, index from zero from the fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2. Use in a loop or condition - script function

**Parameters and execution flow:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), where it is used, waits 250 milliseconds.
- The manual/debug pause and the configured shutdown pause are taken into account. The 1 state does not guarantee that the script is currently consuming CPU or receiving server data.
- int — status code: 0 = no/unknown, 1 = running, 2 = pause. This is not a bool: explicitly compare with 1 or 2.
- Mandatory ScriptIndex is an integer, index from zero from the fresh GetScriptsList. For a negative or missing index, the described empty/unknown result is returned. Do not pass the subject serial, procedure name, or ID run from IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Below Main is the entire function. Its parameters and result are explained separately from the API-command it calls.
- IsScriptActive converts 1 and 2 to true and 0 to false. GetScriptState itself still returns a numeric status code.
- int — status code: 0 = no/unknown, 1 = running, 2 = pause. This is not a bool: explicitly compare with 1 or 2.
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
