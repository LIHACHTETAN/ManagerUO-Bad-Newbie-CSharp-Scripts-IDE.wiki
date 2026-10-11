[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Parameters

- `file` — Mandatory path/name of the program or document; converted to text, outer spaces are removed. An empty value gives 0 and an error message. To select the exact program, use the full path; There is no need to add outer quotes to the file itself.
- `workingDirectory` — Optional working folder of the process. If there is a omission or an empty line, the folder of the current script is taken. If runtime does not have such a folder, bridge uses the client's current working folder. This is not always the game folder or the EXE client folder.
- `hidden` — Optional boolean value, default false. true disables opening through the OS shell and requests launch without a console window; you need an executable file. false allows document associations. The GUI-program itself can still show its window.

## Return value

int: 1 (true) if Process.Start returned a process object; otherwise 0 (false). In C# check result == 1 or result != 0; int cannot be directly compared to true. This is not PID, an exit code, or confirmation of completion of work. If an exception occurs, an error is output and 0 is returned. When opening a document through an already running program, the OS sometimes does not return a new process: 0 in this case does not prove that the document was not opened.

## Behavior

- Only overloads of one to four arguments are allowed, in the order specified. To specify hidden and leave the default working folder, pass an empty string as the third argument. Conversions of file/parameters/workingDirectory to text do not check for the existence of the file in advance.
- The default folder is determined by the currently executing script. With hidden=true the relative program path is first checked against workingDirectory. The partial OS name lookup and associations are system specific; the full path eliminates ambiguity. If the working folder or program is not available, startup may fail.
- The external process runs independently. Launch does not wait for it to complete, does not read stdout/stderr, and does not terminate it when the script is stopped. true for hidden is a request for a launch method, and not a guarantee of the invisibility of any windows. The Process object is released after the request; the running program itself continues to run.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Open a ready-made mining report - direct script

**Parameters and execution flow:**

- Place the existing loot-report.txt next to the script. The OS opens it with the application assigned to the .txt. Main returns the result of the Launch request, not the contents of the report or confirmation that it was read.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Pass path with spaces to editor - script function

**Parameters and execution flow:**

- The folder and report must exist; replace them with your own. Chr(34) encloses the full path of the report in double quotes inside arguments. notepad.exe must be accessible to the system. false enables the normal editor window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Prepare a list of local logs without a console window - script class

**Parameters and execution flow:**

- The Windows example runs the built-in cmd.exe. In the script folder, log-files.txt with a list of *.logs is created or overwritten. An empty third argument saves the script folder, true hides the console. true from Main means only launch: the file may not be ready yet, and the absence of *.log or a utility error does not change the already obtained result Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
