[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Parameters

- `subrutineName` - Optional string: name of the running procedure, for example Harvest; or the exact key from the directory, for example harvest.csx::Main. Case is not important. "all" means stop all and is equivalent to UO.TerminateAll(). An empty string, like no argument, selects the last running procedure. An unknown non-empty name doesn't stop anything.

## Return value

void: The command does not return a number and does not wait for the worker thread to terminate. She immediately requests a cancellation. Execution stops at the next cancellation check; pauses, breakpoints, and built-in waits are interrupted. Server actions already dispatched before cancellation are not rolled back.

## Behavior

- UO.Terminate() selects procedures by run order rather than by name, editor line, last action time, or display order. A paused procedure is also considered running.
- The local target belonging to this run is cleared and the remaining automatic route is canceled. Motion cancellation is performed on the game thread; if the route has already been replaced by another run or user, the previous owner does not stop it. Steps sent to the server are not recalled.
- The command remains available when the setting for one simultaneous launch is enabled. A canceled procedure frees up space only after its worker thread has been cleared; Before this, the new launch is skipped.
- Stopping by name also cancels the corresponding pending starts. Completed procedures are not changed. The client reports the absence of a suitable launch in the status. A stuck call to a third-party native plugin that does not support cancellation cannot be safely interrupted by forcefully killing the thread.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Stop harvesting by name, leaving other procedures - direct script

**Parameters and execution flow:**

- The single parameter subrutineName receives the value procedureName, which is the string Harvest.
- All simultaneously running procedures with the name Harvest receive cancellation, including from different files. A procedure with a different name, such as Heal, continues to run.
- Print indicates that a cancellation request has been sent, rather than confirming the completion of all threads. This utility method must be able to run; when the prohibition of parallel procedures is enabled, use the same UO.Terminate("Harvest") directly in the command macro.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Select Main only from a specific file - script function

**Parameters and execution flow:**

- The subrutineName parameter receives the full key harvest.csx::Main: the filename relative to Autoload, two colons and the name of the procedure.
- Replace the example key with the exact key of your procedure. For the second advertisement of the same name, the directory may contain the suffix #2.
- This key does not match heal.csx::Main: the other file remains running. If the key is not found, no random procedure is selected.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Compatible console form via Exec - script class

**Parameters and execution flow:**

- UO.Exec receives one string command parameter. Inside the line, terminate is a command, and Harvest is its only argument with the name of the procedure.
- This is the same stop request as UO.Terminate("Harvest"). In game chat, the standard prefix is ​​,terminate Harvest.
- Do not add the file name instead of the procedure name without the ::; separator. For precise selection, use the form of the previous example.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Stop last run when health is low - direct script

**Parameters and execution flow:**

- The form without arguments selects the last running script, including the paused one. This is a policy by example, not a mandatory response to poor health; a message is displayed before the cancellation request.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
