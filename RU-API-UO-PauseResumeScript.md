[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.PauseResumeScript(object? arg0);
```

Переключает ручную паузу одного активного запуска. Используйте для временной остановки добычи или другой процедуры без потери её текущего выполнения.

## Параметры

- `ScriptIndex` — Обязательный ScriptIndex — текущий индекс запуска: 0 обозначает первый, далее 1, 2… Получайте его через GetScriptsList; это не serial, имя файла и не результат StartScript. Отрицательный/отсутствующий индекс ничего не меняет.

## Возвращает

void — возвращаемого значения нет. Не сравнивайте вызов с true/1. Состояние проверяйте отдельным чтением GetScriptState; результат такого чтения — 0 (нет запуска), 1 (работает), 2 (пауза).

## Поведение

- Работает только с запусками текущего сеанса. Открытая вкладка без выполнения не является активным запуском. Остановка не удаляет исходный файл и не отключает соединение с сервером.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.
- Это переключатель, а не команда «всегда продолжить». Ручная и автоматическая паузы независимы: переключение ручной не снимает паузу разрыва связи. Код 2 не объясняет причину паузы. Если остановить таким образом собственный запуск, следующий вызов для его продолжения он сам выполнить не сможет; возобновляйте из IDE/менеджера или другого скрипта.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Переключить паузу по имени — прямой скрипт

**Параметры и ход выполнения:**

- MineOre — пример отображаемого имени уже работающей процедуры. FindNamedRun возвращает первый совпавший индекс или -1. Вызывайте из другого контроллера; повторный вызов меняет ручную паузу обратно.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Поставить работающий запуск на паузу — функция сценария

**Параметры и ход выполнения:**

- Проверка == 1 ограничивает действие работающим запуском. Значение 2 не используется как указание «снять ручную паузу», потому что оно может означать отсутствие связи.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Выбрать запуск по файлу — класс сценария

**Параметры и ход выполнения:**

- Замените абсолютный путь своим. FindFileRun сравнивает пути без учёта регистра и возвращает первый запуск этого файла; в одном файле могут выполняться несколько процедур.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```
