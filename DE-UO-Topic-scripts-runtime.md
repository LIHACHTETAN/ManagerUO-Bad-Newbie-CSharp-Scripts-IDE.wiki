[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Skripte und Laufzeit

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Starten, Anhalten, Stoppen von Skripten und Prozeduren, Instanzinformationen, Ereignissen und Warten. Terminate und StopScript arbeiten auf unterschiedlichen Ausführungsebenen.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| StartScript | [UO.StartScript](DE-API-UO-StartScript) |
| StopScript | [UO.StopScript](DE-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](DE-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](DE-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](DE-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](DE-API-UO-GetScriptsList) · [UO.GetScriptsCount](DE-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](DE-API-UO-GetScriptName) · [UO.SetScriptName](DE-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](DE-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](DE-API-UO-CallSub) |
| SubExists | [UO.SubExists](DE-API-UO-SubExists) |
| Events | [UO.SetEvent](DE-API-UO-SetEvent) · [UO.SetEventProc](DE-API-UO-SetEventProc) |
| Timers | [UO.Timer](DE-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](DE-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Skriptlebenszyklus

[UO.StartScript](DE-API-UO-StartScript) · [UO.StopScript](DE-API-UO-StopScript) · [UO.StopAllScripts](DE-API-UO-StopAllScripts) · [UO.PauseResumeScript](DE-API-UO-PauseResumeScript) · [UO.GetScriptName](DE-API-UO-GetScriptName) · [UO.SetScriptName](DE-API-UO-SetScriptName) · [UO.GetScriptPath](DE-API-UO-GetScriptPath) · [UO.GetScriptsCount](DE-API-UO-GetScriptsCount) · [UO.GetScriptsList](DE-API-UO-GetScriptsList) · [UO.GetScriptState](DE-API-UO-GetScriptState) · [UO.Exec](DE-API-UO-Exec) · [UO.Launch](DE-API-UO-Launch)

### Verfahren / Ereignisse

[UO.CallSub](DE-API-UO-CallSub) · [UO.SubExists](DE-API-UO-SubExists) · [UO.FunRunning](DE-API-UO-FunRunning) · [UO.Terminate](DE-API-UO-Terminate) · [UO.TerminateAll](DE-API-UO-TerminateAll) · [UO.SetEvent](DE-API-UO-SetEvent) · [UO.SetEventProc](DE-API-UO-SetEventProc)

### Timer / Waiting

UO.Wait · [UO.Waiting](DE-API-UO-Waiting) · [UO.Timer](DE-API-UO-Timer) · [UO.Time](DE-API-UO-Time) · [UO.Date](DE-API-UO-Date)

### Disconnect Verhalten

[UO.GetPauseScriptOnDisconnectStatus](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](DE-API-UO-SetPauseScriptOnDisconnectStatus)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetScriptsList

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-TerminateAll)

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
