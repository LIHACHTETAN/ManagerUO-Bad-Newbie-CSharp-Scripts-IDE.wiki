[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Scripts et exécution

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Démarrez, mettez en pause, arrêtez les scripts et les procédures, les informations sur les instances, les événements et attendez. Terminate et StopScript fonctionnent à différents niveaux d'exécution.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| StartScript | [UO.StartScript](FR-API-UO-StartScript) |
| StopScript | [UO.StopScript](FR-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](FR-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](FR-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](FR-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](FR-API-UO-GetScriptsList) · [UO.GetScriptsCount](FR-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](FR-API-UO-GetScriptName) · [UO.SetScriptName](FR-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](FR-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](FR-API-UO-CallSub) |
| SubExists | [UO.SubExists](FR-API-UO-SubExists) |
| Events | [UO.SetEvent](FR-API-UO-SetEvent) · [UO.SetEventProc](FR-API-UO-SetEventProc) |
| Timers | [UO.Timer](FR-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](FR-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Cycle de vie des scripts

[UO.StartScript](FR-API-UO-StartScript) · [UO.StopScript](FR-API-UO-StopScript) · [UO.StopAllScripts](FR-API-UO-StopAllScripts) · [UO.PauseResumeScript](FR-API-UO-PauseResumeScript) · [UO.GetScriptName](FR-API-UO-GetScriptName) · [UO.SetScriptName](FR-API-UO-SetScriptName) · [UO.GetScriptPath](FR-API-UO-GetScriptPath) · [UO.GetScriptsCount](FR-API-UO-GetScriptsCount) · [UO.GetScriptsList](FR-API-UO-GetScriptsList) · [UO.GetScriptState](FR-API-UO-GetScriptState) · [UO.Exec](FR-API-UO-Exec) · [UO.Launch](FR-API-UO-Launch)

### Procédures / Événements

[UO.CallSub](FR-API-UO-CallSub) · [UO.SubExists](FR-API-UO-SubExists) · [UO.FunRunning](FR-API-UO-FunRunning) · [UO.Terminate](FR-API-UO-Terminate) · [UO.TerminateAll](FR-API-UO-TerminateAll) · [UO.SetEvent](FR-API-UO-SetEvent) · [UO.SetEventProc](FR-API-UO-SetEventProc)

### Minuteries / Waiting

UO.Wait · [UO.Waiting](FR-API-UO-Waiting) · [UO.Timer](FR-API-UO-Timer) · [UO.Time](FR-API-UO-Time) · [UO.Date](FR-API-UO-Date)

### Disconnect Comportement

[UO.GetPauseScriptOnDisconnectStatus](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](FR-API-UO-SetPauseScriptOnDisconnectStatus)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetScriptsList

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Paramètres, résultat et tous les scénarios](FR-API-UO-TerminateAll)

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
