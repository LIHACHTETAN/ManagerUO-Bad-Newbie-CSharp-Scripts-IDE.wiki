[Українська](UO-Topic-scripts-runtime) · [Русский](RU-UO-Topic-scripts-runtime) · [English](EN-UO-Topic-scripts-runtime) · [Deutsch](DE-UO-Topic-scripts-runtime) · [Français](FR-UO-Topic-scripts-runtime) · [Italiano](IT-UO-Topic-scripts-runtime) · [Español](ES-UO-Topic-scripts-runtime) · [繁體中文](ZH-TW-UO-Topic-scripts-runtime) · [日本語](JA-UO-Topic-scripts-runtime) · [한국어](KO-UO-Topic-scripts-runtime)

# Скрипты и среда выполнения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Запуск, пауза, остановка скриптов и процедур, сведения об экземплярах, события и ожидание. Terminate и StopScript работают на разных уровнях выполнения.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| StartScript | [UO.StartScript](RU-API-UO-StartScript) |
| StopScript | [UO.StopScript](RU-API-UO-StopScript) |
| StopAllScripts | [UO.StopAllScripts](RU-API-UO-StopAllScripts) |
| PauseResumeScript | [UO.PauseResumeScript](RU-API-UO-PauseResumeScript) |
| Script State | [UO.GetScriptState](RU-API-UO-GetScriptState) |
| Script List | [UO.GetScriptsList](RU-API-UO-GetScriptsList) · [UO.GetScriptsCount](RU-API-UO-GetScriptsCount) |
| Script Name | [UO.GetScriptName](RU-API-UO-GetScriptName) · [UO.SetScriptName](RU-API-UO-SetScriptName) |
| Script Path | [UO.GetScriptPath](RU-API-UO-GetScriptPath) |
| CallSub | [UO.CallSub](RU-API-UO-CallSub) |
| SubExists | [UO.SubExists](RU-API-UO-SubExists) |
| Events | [UO.SetEvent](RU-API-UO-SetEvent) · [UO.SetEventProc](RU-API-UO-SetEventProc) |
| Timers | [UO.Timer](RU-API-UO-Timer) · UO.Wait |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](RU-API-UO-SetPauseScriptOnDisconnectStatus) |

<a id="все-команды-темы"></a>
## Все команды темы

### Жизненный цикл скрипта

[UO.StartScript](RU-API-UO-StartScript) · [UO.StopScript](RU-API-UO-StopScript) · [UO.StopAllScripts](RU-API-UO-StopAllScripts) · [UO.PauseResumeScript](RU-API-UO-PauseResumeScript) · [UO.GetScriptName](RU-API-UO-GetScriptName) · [UO.SetScriptName](RU-API-UO-SetScriptName) · [UO.GetScriptPath](RU-API-UO-GetScriptPath) · [UO.GetScriptsCount](RU-API-UO-GetScriptsCount) · [UO.GetScriptsList](RU-API-UO-GetScriptsList) · [UO.GetScriptState](RU-API-UO-GetScriptState) · [UO.Exec](RU-API-UO-Exec) · [UO.Launch](RU-API-UO-Launch)

### Процедуры/Мероприятия

[UO.CallSub](RU-API-UO-CallSub) · [UO.SubExists](RU-API-UO-SubExists) · [UO.FunRunning](RU-API-UO-FunRunning) · [UO.Terminate](RU-API-UO-Terminate) · [UO.TerminateAll](RU-API-UO-TerminateAll) · [UO.SetEvent](RU-API-UO-SetEvent) · [UO.SetEventProc](RU-API-UO-SetEventProc)

### Таймеры / Waiting

UO.Wait · [UO.Waiting](RU-API-UO-Waiting) · [UO.Timer](RU-API-UO-Timer) · [UO.Time](RU-API-UO-Time) · [UO.Date](RU-API-UO-Date)

### Disconnect Поведение

[UO.GetPauseScriptOnDisconnectStatus](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](RU-API-UO-SetPauseScriptOnDisconnectStatus)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetScriptsList

[Параметры, результат и все сценарии](RU-API-UO-GetScriptsList)

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### UO.TerminateAll

[Параметры, результат и все сценарии](RU-API-UO-TerminateAll)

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
