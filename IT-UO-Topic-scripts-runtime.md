[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Script e tempo di esecuzione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Avvia, metti in pausa, interrompi script e procedure, informazioni sull'istanza, eventi e attesa. Terminate e StopScript operano a diversi livelli di esecuzione.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| StartScript | [UO.StartScript](IT-API-UO-StartScript) |
| StopScript | [UO.StopScript](IT-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](IT-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](IT-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](IT-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](IT-API-UO-GetScriptsList) · [UO.GetScriptsCount](IT-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](IT-API-UO-GetScriptName) · [UO.SetScriptName](IT-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](IT-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](IT-API-UO-CallSub) |
| SubExists | [UO.SubExists](IT-API-UO-SubExists) |
| Events | [UO.SetEvent](IT-API-UO-SetEvent) · [UO.SetEventProc](IT-API-UO-SetEventProc) |
| Timers | [UO.Timer](IT-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](IT-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Ciclo di vita dello script

[UO.StartScript](IT-API-UO-StartScript) · [UO.StopScript](IT-API-UO-StopScript) · [UO.StopAllScripts](IT-API-UO-StopAllScripts) · [UO.PauseResumeScript](IT-API-UO-PauseResumeScript) · [UO.GetScriptName](IT-API-UO-GetScriptName) · [UO.SetScriptName](IT-API-UO-SetScriptName) · [UO.GetScriptPath](IT-API-UO-GetScriptPath) · [UO.GetScriptsCount](IT-API-UO-GetScriptsCount) · [UO.GetScriptsList](IT-API-UO-GetScriptsList) · [UO.GetScriptState](IT-API-UO-GetScriptState) · [UO.Exec](IT-API-UO-Exec) · [UO.Launch](IT-API-UO-Launch)

### Procedure/Eventi

[UO.CallSub](IT-API-UO-CallSub) · [UO.SubExists](IT-API-UO-SubExists) · [UO.FunRunning](IT-API-UO-FunRunning) · [UO.Terminate](IT-API-UO-Terminate) · [UO.TerminateAll](IT-API-UO-TerminateAll) · [UO.SetEvent](IT-API-UO-SetEvent) · [UO.SetEventProc](IT-API-UO-SetEventProc)

### Temporizzatori / Waiting

UO.Wait · [UO.Waiting](IT-API-UO-Waiting) · [UO.Timer](IT-API-UO-Timer) · [UO.Time](IT-API-UO-Time) · [UO.Date](IT-API-UO-Date)

### Disconnect Comportamento

[UO.GetPauseScriptOnDisconnectStatus](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](IT-API-UO-SetPauseScriptOnDisconnectStatus)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetScriptsList

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Parametri, risultato e tutti gli scenari](IT-API-UO-TerminateAll)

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
