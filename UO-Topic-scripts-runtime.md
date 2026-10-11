[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Scripts & Runtime

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Запуск, пауза, зупинка скриптів та процедур, відомості про екземпляри, події та очікування. Terminate та StopScript працюють на різних рівнях виконання.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| StartScript | [UO.StartScript](API-UO-StartScript) |
| StopScript | [UO.StopScript](API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](API-UO-GetScriptsList) · [UO.GetScriptsCount](API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](API-UO-GetScriptName) · [UO.SetScriptName](API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](API-UO-CallSub) |
| SubExists | [UO.SubExists](API-UO-SubExists) |
| Events | [UO.SetEvent](API-UO-SetEvent) · [UO.SetEventProc](API-UO-SetEventProc) |
| Timers | [UO.Timer](API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Життєвий цикл сценарію

[UO.StartScript](API-UO-StartScript) · [UO.StopScript](API-UO-StopScript) · [UO.StopAllScripts](API-UO-StopAllScripts) · [UO.PauseResumeScript](API-UO-PauseResumeScript) · [UO.GetScriptName](API-UO-GetScriptName) · [UO.SetScriptName](API-UO-SetScriptName) · [UO.GetScriptPath](API-UO-GetScriptPath) · [UO.GetScriptsCount](API-UO-GetScriptsCount) · [UO.GetScriptsList](API-UO-GetScriptsList) · [UO.GetScriptState](API-UO-GetScriptState) · [UO.Exec](API-UO-Exec) · [UO.Launch](API-UO-Launch)

### Процедури / Події

[UO.CallSub](API-UO-CallSub) · [UO.SubExists](API-UO-SubExists) · [UO.FunRunning](API-UO-FunRunning) · [UO.Terminate](API-UO-Terminate) · [UO.TerminateAll](API-UO-TerminateAll) · [UO.SetEvent](API-UO-SetEvent) · [UO.SetEventProc](API-UO-SetEventProc)

### Таймери / Waiting

UO.Wait · [UO.Waiting](API-UO-Waiting) · [UO.Timer](API-UO-Timer) · [UO.Time](API-UO-Time) · [UO.Date](API-UO-Date)

### Disconnect Поведінка

[UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetScriptsList

[Параметри, результат та всі сценарії](API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Параметри, результат та всі сценарії](API-UO-TerminateAll)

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
