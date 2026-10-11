[Українська](API-UO-StopScript) · [Русский](RU-API-UO-StopScript) · [English](EN-API-UO-StopScript) · [Deutsch](DE-API-UO-StopScript) · [Français](FR-API-UO-StopScript) · [Italiano](IT-API-UO-StopScript) · [Español](ES-API-UO-StopScript) · [繁體中文](ZH-TW-API-UO-StopScript) · [日本語](JA-API-UO-StopScript) · [한국어](KO-API-UO-StopScript)

# UO.StopScript

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.StopScript(object? arg0);
```

Requests the cancellation of one active launch, including one that is paused. Use when this run needs to be completed rather than continued later.

## Parameters

- `ScriptIndex` - Mandatory ScriptIndex - current launch index: 0 means the first one, then 1, 2... Get it through GetScriptsList; it is not serial, the file name and not the result StartScript. A negative/missing index doesn't change anything.

## Return value

void - no return value. Don't compare the call to true/1. Check the condition by separately reading GetScriptState; the result of such a reading is 0 (no start), 1 (running), 2 (pause).

## Behavior

- Works only with runs of the current session. An open tab without execution is not an active launch. Stopping does not delete the original file or disconnect the connection to the server.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.
- Cancellation is cooperative: waits for a pause and is checked by the engine; Actions already sent to the server are not cancelled. A canceled launch is immediately removed from the active list, although resource release may still continue. Do not check completion against the previous index: there may already be another run under it.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Stop one procedure - direct script

**Parameters and execution flow:**

- MineOre — launch name. -1 is not transferred to StopScript. After stopping, the saved index is no longer used.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Stop a paused startup - script function

**Parameters and execution flow:**

- Code 2 selects a paused run. StopScript ends it rather than unpauses it; other tasks continue.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Stop running from a specific file - script class

**Parameters and execution flow:**

- The absolute path selects the first active run of the file. This is not deleting a file or stopping all procedures from that file.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```
