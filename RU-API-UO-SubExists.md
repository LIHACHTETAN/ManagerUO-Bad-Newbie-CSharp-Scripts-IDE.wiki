[Українська](API-UO-SubExists) · [Русский](RU-API-UO-SubExists) · [English](EN-API-UO-SubExists) · [Deutsch](DE-API-UO-SubExists) · [Français](FR-API-UO-SubExists) · [Italiano](IT-API-UO-SubExists) · [Español](ES-API-UO-SubExists) · [繁體中文](ZH-TW-API-UO-SubExists) · [日本語](JA-API-UO-SubExists) · [한국어](KO-API-UO-SubExists)

# UO.SubExists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.SubExists(object? arg0);
```

Проверяет, зарегистрирован ли C#-делегат с указанным именем в текущем выполнении. Это реестр callback-функций данной сессии, без автоматического поиска произвольных методов через reflection; явно загруженные файловые входы также доступны по ключу.

## Параметры

- `arg0` — строковое имя, заданное RegisterRoutine. Пробелы по краям удаляются; поиск зарегистрированного имени не зависит от регистра.

## Возвращает

int: 1 — условие выполнено, 0 — не выполнено. Сохраните результат одного вызова, если он нужен нескольким проверкам.

## Поведение

- Регистрация и задачи принадлежат одному выполнению. Другой персонаж, профиль или последующий запуск имеет собственный реестр.
- RegisterRoutine принимает `Action`, `Func<Task>` либо делегат с массивом строковых аргументов для Exec. Удаление регистрации не запускает код и исключает дальнейший поиск имени.
- Основной скрипт должен оставаться активным, пока нужны его помощники: после его окончания задачи отменяются, а регистрации и подписки освобождаются.
- FunRunning не является индексом менеджера. GetScriptsList и GetScriptState описывают самостоятельные запуски файлов; локальный callback отдельного индекса не получает.
- Ошибка callback передаётся основному скрипту на следующей проверке. WaitAsync, UO.Wait и инструментированные C#-циклы поддерживают паузу, отмену и обработку очереди событий.

## Загруженные C#-файлы

Помимо локальных делегатов, текущий менеджер поддерживает явно загруженные C#-входы с ключом вроде Child.csx::Main. SubExists и FunRunning принимают такой ключ; CallSub запускает файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передаёт Args. Ключ с пробелами заключается в кавычки внутри Exec. Уникальное короткое имя допустимо, неоднозначное имя не выбирает случайный файл. Локальная регистрация имеет приоритет. Файловый запуск получает собственный контекст и время жизни в текущем мире/менеджере; локальные делегаты принадлежат выполнению, которое их зарегистрировало.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Запустить доступную необязательную процедуру — прямой скрипт

**Параметры и ход выполнения:**

- Команда возвращает int: в C# проверяйте result != 0 или result == 1; прямое сравнение с true недопустимо. Определение WeightWatch приведено ниже и регистрируется через RegisterRoutine перед вызовом команды.
- Сохраните пример как отдельный файл, загрузите его в IDE/менеджер и запускайте Main, чтобы остальные процедуры попали в каталог. WeightWatch/ManaWatch — полностью определённые здесь учебные процедуры: три замера веса/маны с интервалом UO.Wait(1000), то есть 1000 мс, вывод только при входе в мир. Это не постоянный мониторинг; пауза может растянуть время. Для примера с двумя задачами должен быть разрешён одновременный запуск процедур.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Выбрать запасной обработчик — функция сценария

**Параметры и ход выполнения:**

- WeightWatch может быть загружен из другого файла. Если его нет, выбирается объявленный здесь ManaWatch. Если основной найден, но не может запуститься, автоматического перехода к запасному не будет.
- Сохраните пример как отдельный файл, загрузите его в IDE/менеджер и запускайте Main, чтобы остальные процедуры попали в каталог. WeightWatch/ManaWatch — полностью определённые здесь учебные процедуры: три замера веса/маны с интервалом UO.Wait(1000), то есть 1000 мс, вывод только при входе в мир. Это не постоянный мониторинг; пауза может растянуть время. Для примера с двумя задачами должен быть разрешён одновременный запуск процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Проверить оба определения перед запуском — класс сценария

**Параметры и ход выполнения:**

- HaveMonitors проверяет два имени через &&. При отсутствии хотя бы одного Main не вызывает ни одну задачу. Проверяется комплект определений, а не гарантия успешного одновременного запуска.
- Сохраните пример как отдельный файл, загрузите его в IDE/менеджер и запускайте Main, чтобы остальные процедуры попали в каталог. WeightWatch/ManaWatch — полностью определённые здесь учебные процедуры: три замера веса/маны с интервалом UO.Wait(1000), то есть 1000 мс, вывод только при входе в мир. Это не постоянный мониторинг; пауза может растянуть время. Для примера с двумя задачами должен быть разрешён одновременный запуск процедур.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
