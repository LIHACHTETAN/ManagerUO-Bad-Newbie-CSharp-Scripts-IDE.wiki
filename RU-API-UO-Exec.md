[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Exec(object? arg0);
```

Выполняет текстовую игровую команду либо запускает зарегистрированный C#-делегат или загруженный C#-файл.

## Параметры

- `arg0` — строка команды: например "useskill Hiding", "exec Worker 42" или "exec Child.csx::Main 'north gate' 42". Выражение C# вроде 2+3 внутри строки автоматически не вычисляется.

## Возвращает

void: результата нет. Возврат управления не означает окончания запуска или подтверждения игрового действия сервером.

## Поведение

- Сначала проверяется локальный реестр RegisterRoutine. Поддерживаются "Name args", "exec Name args" и "_exec Name args". Делегат получает string[]: аргумент 42 остаётся строкой "42", а '00123' сохраняет ведущие нули. Одинарные либо двойные кавычки объединяют аргумент с пробелами; '' задаёт пустую строку. Незакрытая кавычка вызывает ошибку. В этом маршруте обратный слеш сохраняется буквально; не используйте синтаксис экранирования C# внутри уже готового текста команды.
- Локальный делегат запускается асинхронно. Для ожидания его окончания используйте FunRunning и WaitAsync. Повторный запуск активного имени не создаёт копию и не снимает паузу. Ошибка помощника передаётся основному скрипту на контрольной точке.
- Явно загруженные файловые входы запускаются текущим менеджером с собственным Args и временем жизни. Само принятие запроса запуска ещё не означает, что файл закончил работу.
- Обычные игровые команды передаются native-диспетчеру. Там сохраняются контракты параметров соответствующей UO-команды; Print/Msg/Say/ConsolePrint/TextPrint объединяют остаток строки в текст. Для точных C#-типов и выражений используйте прямой вызов вроде UO.UseSkill("Hiding"). Неизвестная команда, неподходящие аргументы или кавычки могут вызвать исключение, перехватываемое try/catch.
- Консольные алиасы: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## Загруженные C#-файлы

Помимо локальных делегатов, текущий менеджер поддерживает явно загруженные C#-входы с ключом вроде Child.csx::Main. SubExists и FunRunning принимают такой ключ; CallSub запускает файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передаёт Args. Ключ с пробелами заключается в кавычки внутри Exec. Уникальное короткое имя допустимо, неоднозначное имя не выбирает случайный файл. Локальная регистрация имеет приоритет. Файловый запуск получает собственный контекст и время жизни в текущем мире/менеджере; локальные делегаты принадлежат выполнению, которое их зарегистрировало.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Использовать выбранный навык — прямой скрипт

**Параметры и ход выполнения:**

- Hiding — единственный аргумент UseSkill. При входе в мир клиент отправляет запрос использования навыка; успех скрытия определяет сервер. Та же операция прямым вызовом: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Передать строковую метку локальной процедуре — функция сценария

**Параметры и ход выполнения:**

- SelectSavedRoute определена ниже и записывает название выбранного маршрута. Кавычки вокруг 00123 сохраняют ведущие нули. Exec запускает зарегистрированный делегат асинхронно. Цикл с FunRunning и WaitAsync явно ожидает его окончания, затем сценарий возвращает строку 00123. Это учебное сохранение имени, а не команда движения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Запустить отдельного наблюдателя — класс сценария

**Параметры и ход выполнения:**

- Запускайте этот C#-скрипт: RegisterRoutine связывает имя WeightWatch с объявленной функцией текущего выполнения. exec WeightWatch запускает три замера веса с интервалом 1000 мс и не ждёт их завершения. Основной скрипт остаётся активным, пока работает локальный помощник; у помощника нет отдельного индекса менеджера. Если задача уже на паузе, повторный Exec её не возобновляет.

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
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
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

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Загрузить скрипт из папки с пробелами — прямой скрипт

**Параметры и ход выполнения:**

- Замените путь существующим C#-файлом со своей процедурой Main. startscript загружает файл и запрашивает запуск Main. Кавычки принадлежат текстовой команде; обратные слеши пути сохраняются. Ошибки запуска смотрите в IDE, так как Exec не возвращает подтверждения.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
