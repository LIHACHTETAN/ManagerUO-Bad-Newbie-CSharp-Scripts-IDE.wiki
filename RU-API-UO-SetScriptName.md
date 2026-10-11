[Українська](API-UO-SetScriptName) · [Русский](RU-API-UO-SetScriptName) · [English](EN-API-UO-SetScriptName) · [Deutsch](DE-API-UO-SetScriptName) · [Français](FR-API-UO-SetScriptName) · [Italiano](IT-API-UO-SetScriptName) · [Español](ES-API-UO-SetScriptName) · [繁體中文](ZH-TW-API-UO-SetScriptName) · [日本語](JA-API-UO-SetScriptName) · [한국어](KO-API-UO-SetScriptName)

# UO.SetScriptName

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetScriptName(object? arg0, object? arg1);
```

Меняет отображаемое имя одного активного запуска. Помогает различать выполняющиеся задачи в списке и через GetScriptName.

## Параметры

- `ScriptIndex` — Обязательный ScriptIndex — текущий индекс запуска: 0 обозначает первый, далее 1, 2… Получайте его через GetScriptsList; это не serial, имя файла и не результат StartScript. Отрицательный/отсутствующий индекс ничего не меняет.
- `Value` — Обязательный Value — новое имя, преобразуемое в строку. Пробелы допустимы; пустая строка также допустима. Это подпись текущего запуска, а не новое имя файла или процедуры в исходнике.

## Возвращает

void — возвращаемого значения нет. Не сравнивайте вызов с true/1. Состояние проверяйте отдельным чтением GetScriptState; результат такого чтения — 0 (нет запуска), 1 (работает), 2 (пауза).

## Поведение

- Работает только с запусками текущего сеанса. Открытая вкладка без выполнения не является активным запуском. Остановка не удаляет исходный файл и не отключает соединение с сервером.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Дать задаче понятное имя — прямой скрипт

**Параметры и ход выполнения:**

- MineOre ищется в активных запусках, Mining — новая подпись. Имена внутри кавычек придуманы пользователем и могут быть заменены.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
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

### 2. Различить задачи из разных файлов — функция сценария

**Параметры и ход выполнения:**

- Замените wantedPath своим абсолютным путём. Меняется подпись первого активного запуска этого файла, а файл на диске остаётся на прежнем месте.
- Индексы динамические: после завершения другого запуска позиции могут сдвинуться. Несколько API-вызовов не являются атомарной операцией. Примеры рассчитаны на отсутствие параллельного изменения списка; ищите нужный запуск заново перед действием и не храните индекс через UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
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
```

### 3. Добавить состояние в подпись — класс сценария

**Параметры и ход выполнения:**

- GetScriptState = 2 добавляет текст paused к имени. Это однократная подпись: она не обновляется автоматически после продолжения и не управляет самой паузой.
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
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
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
}
```
