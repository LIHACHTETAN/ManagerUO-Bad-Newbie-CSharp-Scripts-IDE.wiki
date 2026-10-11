[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.FunRunning(object? arg0);
```

Перевіряє, чи виконується зареєстрований C#-callback із зазначеним ім'ям. Результат 1 включає ручну паузу; завершена чи скасовується завдання дає 0.

## Параметри

- `arg0` — рядкове ім’я, задане RegisterRoutine. Пробіли по краях видаляються; пошук зареєстрованого імені не залежить від регістру.

## Повернене значення

int: 1 — умова виконана, 0 — не виконано. Збережіть результат одного виклику, якщо він потрібний кількох перевірок.

## Поведінка

- Реєстрація та завдання належать одному виконанню. Інший персонаж, профіль чи наступний запуск має власний реєстр.
- ?RegisterRoutine? приймає ?`Action`?, ?`Func<Task>`? або делегат з масивом рядкових аргументів для ?Exec?. Видалення реєстрації не запускає код і унеможливлює подальший пошук імені.
- Основний скрипт повинен залишатися активним, поки потрібні його помічники: після закінчення завдання скасовуються, а реєстрації та підписки звільняються.
- FunRunning не є індексом менеджера. GetScriptsList та GetScriptState описують самостійні запуски файлів; локальний callback окремого індексу не отримує.
- Помилка callback передається основному скрипту на наступній перевірці. WaitAsync, UO.Wait та інструментовані C#-цикли підтримують паузу, скасування та обробку черги подій.

## Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Запустити зареєстрований спостерігач без накладання – прямий скрипт

**Параметри та порядок виконання:**

- Спочатку RegisterRoutine пов'язує ім'я з C#-функцією. FunRunning перевіряє завдання цього виконання, включаючи паузу. Основний скрипт залишається активним до завершення помічника.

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

### 2. Дочекатися завершення та прочитати результат фонової роботи – функція сценарію

**Параметри та порядок виконання:**

- Async-делегат змінює загальний лічильник через `Interlocked`. Після FunRunning=0 результат читається через `Volatile`. Це локальний callback; окремого індексу GetScriptsList у нього немає.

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

### 3. Скасувати зареєстрований async-помічник – клас сценарію

**Параметри та порядок виконання:**

- Terminate вибирає зареєстроване завдання поточного виконання. Очікування WaitAsync використовує її токен скасування. `finally` виконує очищення; подальші ігрові дії скасованого завдання не допускаються.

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
