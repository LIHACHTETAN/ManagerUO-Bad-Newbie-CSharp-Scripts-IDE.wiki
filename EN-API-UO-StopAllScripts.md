[Українська](API-UO-StopAllScripts) · [Русский](RU-API-UO-StopAllScripts) · [English](EN-API-UO-StopAllScripts) · [Deutsch](DE-API-UO-StopAllScripts) · [Français](FR-API-UO-StopAllScripts) · [Italiano](IT-API-UO-StopAllScripts) · [Español](ES-API-UO-StopAllScripts) · [繁體中文](ZH-TW-API-UO-StopAllScripts) · [日本語](JA-API-UO-StopAllScripts) · [한국어](KO-API-UO-StopAllScripts)

# UO.StopAllScripts

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.StopAllScripts();
```

## Parameters

There are no parameters.

## Return value

void - no return value. Don't compare the call to true/1. Check the condition by separately reading GetScriptState; the result of such a reading is 0 (no start), 1 (running), 2 (pause).

## Behavior

- Works only with runs of the current session. An open tab without execution is not an active launch. Stopping does not delete the original file or disconnect the connection to the server.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.
- There are no arguments. Running and suspended procedures, pending queries, and the rerun queue are canceled. The calling script also gets a cancellation: do not put the required save/report after this command. Other profiles and processes are not affected.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Unconditional general stop - direct script

**Parameters and execution flow:**

- The command has empty parentheses. Perform the desired save before calling. The controller itself will also be stopped.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.

```csharp
UO.StopAllScripts();
```

### 2. Stop at character death - script function

**Parameters and execution flow:**

- Connected checks the entrance to the world, Dead checks death. StopAllScripts is called only when both conditions are met; the example checks them once.
- Indexes are dynamic: positions may shift after another run is completed. Multiple API calls are not an atomic operation. The examples are designed for the absence of parallel changes to the list; look for the desired launch again before the action and do not store the index via UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. General stop after five seconds - script class

**Parameters and execution flow:**

- 5000 is the milliseconds in UO.Wait, not the StopAllScripts parameter. Manual or automatic controller pause may delay execution; This is not an independent timer.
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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```
