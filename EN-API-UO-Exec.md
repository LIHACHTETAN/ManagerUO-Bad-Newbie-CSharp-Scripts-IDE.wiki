[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Exec(object? arg0);
```

Executes a text game command or runs a registered C# delegate or a loaded C# file.

## Parameters

- `arg0` - command string: for example, "useskill Hiding", "exec Worker 42" or "exec Child.csx::Main 'north gate' 42". An expression C# like 2+3 inside a string is not automatically evaluated.

## Return value

void: no result. Returning control does not mean the end of the launch or confirmation of the game action by the server.

## Behavior

- The local registry RegisterRoutine is checked first. "Name args", "exec Name args" and "_exec Name args" are supported. The delegate receives string[]: the argument 42 remains the string "42", and '00123' retains leading zeros. Single or double quotes concatenate an argument with spaces; '' specifies an empty string. An unclosed quote causes an error. In this route, the backslash is kept literally; Do not use the C# escape syntax within pre-written command text.
- The local delegate runs asynchronously. To wait for it to finish, use FunRunning and WaitAsync. Restarting the active name does not create a copy and does not remove the pause. The helper error is passed to the main script at the checkpoint.
- Explicitly loaded file entries are started by the current manager with its own Args and lifetime. Just accepting the launch request does not mean that the file has finished working.
- Regular game commands are passed to the native dispatcher. The parameter contracts of the corresponding UO-command are stored there; Print/Msg/Say/ConsolePrint/TextPrint combine the rest of the line into text. For precise C# types and expressions, use a direct call like UO.UseSkill("Hiding"). An unknown command, invalid arguments, or quotes can cause an exception to be caught by try/catch.
- Console aliases: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## Uploaded C#-files

In addition to local delegates, the current manager supports explicitly loaded C#-entries with a key like Child.csx::Main. SubExists and FunRunning accept such a key; CallSub runs the file without Args, and Exec("exec Child.csx::Main 'north gate' 42") passes Args. The key with spaces is enclosed in quotes inside Exec. A unique short name is acceptable, an ambiguous name does not pick a random file. Local registration takes precedence. A file launch gets its own context and lifetime in the current world/manager; local delegates belong to the execution that registered them.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Use selected skill - direct script

**Parameters and execution flow:**

- Hiding is the only argument to UseSkill. Upon entering the world, the client sends a request to use the skill; the success of hiding is determined by the server. Same operation by direct call: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Pass string label to local procedure - script function

**Parameters and execution flow:**

- SelectSavedRoute is defined below and records the name of the selected route. The quotation marks around 00123 preserve leading zeros. Exec runs the registered delegate asynchronously. The loop with FunRunning and WaitAsync explicitly waits for it to finish, then the script returns the string 00123. This is a training name save, not a movement command.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Run a Separate Observer - Script Class

**Parameters and execution flow:**

- Run this C# script: RegisterRoutine associates the name WeightWatch with the declared function of the current execution. exec WeightWatch starts three weight measurements at intervals 1000 ms and does not wait for them to complete. The main script remains active while the local assistant is running; The assistant does not have a separate manager index. If the task is already paused, Exec again does not resume it.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Load script from folder with spaces - direct script

**Parameters and execution flow:**

- Replace the path with the existing C# file with your Main procedure. startscript loads the file and asks Main to run. The quotes belong to the text command; path backslashes are preserved. See IDE for startup errors, as Exec does not return an acknowledgment.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
