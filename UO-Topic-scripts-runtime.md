# Scripts & Runtime

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Запуск, пауза, остановка скриптов и процедур, сведения об экземплярах, события и ожидание. Terminate и StopScript работают на разных уровнях выполнения.

## Разделы


| Тема | Команды и пояснения |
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
| Timers | [UO.Timer](API-UO-Timer) · [UO.Wait](API-UO-Wait) |
| Disconnect Behaviour | [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus) |


<a id="все-команды-темы"></a>
## Все команды темы


### Script Lifecycle


[UO.StartScript](API-UO-StartScript) · [UO.StopScript](API-UO-StopScript) · [UO.StopAllScripts](API-UO-StopAllScripts) · [UO.PauseResumeScript](API-UO-PauseResumeScript) · [UO.GetScriptName](API-UO-GetScriptName) · [UO.SetScriptName](API-UO-SetScriptName) · [UO.GetScriptPath](API-UO-GetScriptPath) · [UO.GetScriptsCount](API-UO-GetScriptsCount) · [UO.GetScriptsList](API-UO-GetScriptsList) · [UO.GetScriptState](API-UO-GetScriptState) · [UO.Exec](API-UO-Exec) · [UO.Launch](API-UO-Launch)


### Procedures / Events


[UO.CallSub](API-UO-CallSub) · [UO.SubExists](API-UO-SubExists) · [UO.FunRunning](API-UO-FunRunning) · [UO.Terminate](API-UO-Terminate) · [UO.TerminateAll](API-UO-TerminateAll) · [UO.SetEvent](API-UO-SetEvent) · [UO.SetEventProc](API-UO-SetEventProc)


### Timers / Waiting


[UO.Wait](API-UO-Wait) · [UO.Waiting](API-UO-Waiting) · [UO.Timer](API-UO-Timer) · [UO.Time](API-UO-Time) · [UO.Date](API-UO-Date)


### Disconnect Behaviour


[UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus) · [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetScriptsList

[Полная карточка: параметры, возврат и разбор](API-UO-GetScriptsList)

```vb
SUB Main()
    # Запускайте Sub Main. Число 0, где оно передано, обозначает индекс; пустые скобки означают
    # отсутствие аргументов. Текст Print — только сообщение примера.
    # Аргументов нет. Каждое число передавайте в соответствующий getter имени, пути или состояния.
    # Полученный массив — отдельный снимок; его изменение не управляет скриптами.
    # Array из Integer: индексы 0..N-1 либо пустой массив. Элементы — числа, а не имена и не
    # текстовые записи.

    Dim indices=UO.GetScriptsList()
    For Each index In indices
        UO.Print(CStr(index) & ": " & UO.GetScriptName(index))
    Next
END SUB
```

### UO.TerminateAll

[Полная карточка: параметры, возврат и разбор](API-UO-TerminateAll)

```vb
SUB Main()
    # У TerminateAll нет параметров. Условие UO.Dead() проверяет смерть персонажа перед очередной
    # итерацией.
    # При выполнении условия отменяются и текущий Main, и остальные запуски Basic. Сообщение Print
    # расположено до остановки, поскольку после неё код этой процедуры прекращается.
    # WAIT(250) задаёт паузу 250 миллисекунд между проверками в этом примере. Команда остановки не
    # меняет длительность обычных пауз скрипта.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # Здесь выполняется одна безопасная итерация вашей работы.
        WAIT(250)
    NEXT
END SUB
```
