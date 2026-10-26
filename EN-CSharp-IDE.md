[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

The Monaco editor runs in the Eclipse Theia shell. Roslyn provides compilation checking, current snippet replacement hints, hover type information, jump to definition, file structure, and overload signatures.

## Create, open and save

| Format | How to use |
| --- | --- |
| `.csx` | C#-scenario of the current game session. `UO`, `Args`, `Cancellation`, `WaitAsync` and `Checkpoint` are available. |
| `.cs` | A typical complete C# program with namespaces and classes: `ICSharpScript`, `Main` or top-level operators. |
| `.csproj` | Project SDK with `NuGet`, `ProjectReference` and normal build/run. |
| `.sln`, `.slnx` | Workspace text files: opening and saving. They are not standalone scripts to run. |
| `.dll` | A managed assembly with a runnable script entry point can run as an artifact. Reference a library without an entry point through `Reference`/`HintPath` or `#r`. After Compile, transfer its `.dll.csharp.json` and dependencies too. |
| `.cse` | Protected script: Run works without a password; a password is required to create protection and recover source through Decrypt. |
| Other text formats | Create, open and save with the original extension, without being forced to rename it to `.csx`. |
| Binary formats | Available viewing or associated application. Do not decode or store binary data as C#-text. |

## Working with the script

- Create a file of the selected format or open an existing one.
- `Validate` shows compilation errors.
- `Run` runs a supported script or project in the current session.
- `Pause`/`Resume` controls current execution; `Stop` requests cancellation.
- Tooltips after `UO.` show game methods, after the variable - members of its C#-type. When hovering, information about the type and signature is visible; Going to the definition opens the corresponding code location.

## Debugging by lines of source code

For `.csx` and regular `.cs`, stop at first executable line, current file and line, breakpoints, `Pause`/`Continue`, go to next line (`Step`) and cancel (`Stop`) are available.

Pause and stop interact with controlled execution points. An arbitrary blocking call to a third party library requires native cancellation support. Entering and exiting arbitrary third-party methods, observing any local variables, and evaluating arbitrary expressions require a separate CLR debugger; these possibilities are not implemented here. Line-by-line `Step` should not be considered complete `StepInto`/`StepOut`.

The editor file and autorun set are managed separately. To run the next time you start the manager profile, save the supported script in the Scripts set of this profile.

[Program Structure](EN-CSharp-Structure) · [Manual C#](EN-CSharp-Language-Manual) · [Complete Reference C#](EN-CSharp-Complete-Reference) · [Game Commands](EN-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
In ordinary `.cs` or `.csproj` code, `Main` or top-level statements take precedence even when the assembly also contains `ICSharpScript`. Without an executable entry point, provide one public, non-abstract `ICSharpScript` class with a public parameterless constructor. Ordinary code accesses the game API through a supplied context or `CSharpScriptContext.Current`; it does not receive an undeclared global `UO` variable.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [C# compilation and decompilation](EN-CSharp-Compile-and-Decompile)
- [Protected C# scripts and passwords](EN-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client and Full_Client include C# scripts and AutoLoad and share a session with Manager. Closing and reopening the game window preserves the connection and running scripts. The embedded C# Scripts IDE is available in Full_Client. In Client, manage scripts through Manager and Macros; enable or disable C# and AutoLoad in Bad Newbie.


[Info / Hide / Mount / Global](EN-Information-and-Shared-Globals)

[Command modes and offline IDE](EN-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

In Manager, the Scripts tab beneath the character table opens debugging. The panel shows actual native UO command calls, arguments, results and errors; select a row to inspect its arguments. Observation starts when the panel opens without restarting the script. Operations handled directly by C#, including UO.Wait, may not appear in this list. Script output is available separately.

<!-- CSHARP-ENTRY-SELECTION -->
## Main and the selected file

Write commands directly in a `.csx` file. The Main label in the run list identifies its main execution. A `.cs` file supports top-level statements, conventional static Main or ICSharpScript. Start, Pause and Stop target the selected file and run. Pause and Stop are disabled for a loaded file that has not started.
