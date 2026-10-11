[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Scripts & Runtime

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Start, pause, stop scripts and procedures, instance information, events and wait. Terminate and StopScript operate at different execution levels.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| StartScript | [UO.StartScript](EN-API-UO-StartScript) |
| StopScript | [UO.StopScript](EN-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](EN-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](EN-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](EN-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](EN-API-UO-GetScriptsList) · [UO.GetScriptsCount](EN-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](EN-API-UO-GetScriptName) · [UO.SetScriptName](EN-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](EN-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](EN-API-UO-CallSub) |
| SubExists | [UO.SubExists](EN-API-UO-SubExists) |
| Events | [UO.SetEvent](EN-API-UO-SetEvent) · [UO.SetEventProc](EN-API-UO-SetEventProc) |
| Timers | [UO.Timer](EN-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](EN-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## All theme commands

### Script Lifecycle

[UO.StartScript](EN-API-UO-StartScript) · [UO.StopScript](EN-API-UO-StopScript) · [UO.StopAllScripts](EN-API-UO-StopAllScripts) · [UO.PauseResumeScript](EN-API-UO-PauseResumeScript) · [UO.GetScriptName](EN-API-UO-GetScriptName) · [UO.SetScriptName](EN-API-UO-SetScriptName) · [UO.GetScriptPath](EN-API-UO-GetScriptPath) · [UO.GetScriptsCount](EN-API-UO-GetScriptsCount) · [UO.GetScriptsList](EN-API-UO-GetScriptsList) · [UO.GetScriptState](EN-API-UO-GetScriptState) · [UO.Exec](EN-API-UO-Exec) · [UO.Launch](EN-API-UO-Launch)

### Procedures / Events

[UO.CallSub](EN-API-UO-CallSub) · [UO.SubExists](EN-API-UO-SubExists) · [UO.FunRunning](EN-API-UO-FunRunning) · [UO.Terminate](EN-API-UO-Terminate) · [UO.TerminateAll](EN-API-UO-TerminateAll) · [UO.SetEvent](EN-API-UO-SetEvent) · [UO.SetEventProc](EN-API-UO-SetEventProc)

### Timers / Waiting

UO.Wait · [UO.Waiting](EN-API-UO-Waiting) · [UO.Timer](EN-API-UO-Timer) · [UO.Time](EN-API-UO-Time) · [UO.Date](EN-API-UO-Date)

### Disconnect Behaviour

[UO.GetPauseScriptOnDisconnectStatus](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](EN-API-UO-SetPauseScriptOnDisconnectStatus)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetScriptsList

[Parameters, result and all scenarios](EN-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Parameters, result and all scenarios](EN-API-UO-TerminateAll)

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
