[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.FunRunning(object? arg0);
```

Проверяет, выполняется ли зарегистрированный C#-callback с указанным именем. Результат 1 включает ручную паузу; завершённая либо отменяющаяся задача даёт 0.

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

### 1. Запустить зарегистрированный наблюдатель без наложения — прямой скрипт

**Параметры и ход выполнения:**

- Сначала RegisterRoutine связывает имя с C#-функцией. FunRunning проверяет задачу этого выполнения, включая паузу. Основной скрипт остаётся активным до завершения помощника.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

### 2. Дождаться завершения и прочитать результат фоновой работы — функция сценария

**Параметры и ход выполнения:**

- Async-делегат меняет общий счётчик через `Interlocked`. После FunRunning=0 результат читается через `Volatile`. Это локальный callback; отдельного индекса GetScriptsList у него нет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

### 3. Отменить зарегистрированный async-помощник — класс сценария

**Параметры и ход выполнения:**

- Terminate выбирает зарегистрированную задачу текущего выполнения. Ожидание WaitAsync использует её токен отмены. `finally` выполняет очистку; дальнейшие игровые действия отменённой задачи не допускаются.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
