[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Exec(object? arg0);
```

Виконує текстову ігрову команду або запускає зареєстрований C#-делегат або завантажений C#-файл.

## Параметри

- `arg0` - рядок команди: наприклад "useskill Hiding", "exec Worker 42" або "exec Child.csx::Main 'north gate' 42". Вираз C# на зразок 2+3 всередині рядка автоматично не обчислюється.

## Повернене значення

void: результату немає. Повернення керування не означає закінчення запуску або підтвердження ігрової дії сервером.

## Поведінка

- Спочатку перевіряється локальний реєстр RegisterRoutine. Підтримуються Name args, "exec Name args" та "_exec Name args". Делегат отримує string[]: аргумент 42 залишається рядком "42", а '00123' зберігає провідні нулі. Одинарні або подвійні лапки поєднують аргумент з пробілами; '' задає порожній рядок. Незакрита лапка викликає помилку. У цьому маршруті зворотний сліш зберігається буквально; не використовуйте синтаксис екранування C# усередині вже готового тексту команди.
- Локальний делегат запускається асинхронно. Для очікування його закінчення використовуйте FunRunning та WaitAsync. Повторний запуск активного імені не створює копію та не знімає паузу. Помилка помічника передається основному скрипту на контрольній точці.
- Явно завантажені файлові входи запускаються поточним менеджером із власним Args та часом життя. Саме прийняття запиту запуску ще означає, що файл закінчив роботу.
- Прості ігрові команди передаються native-диспетчеру. Там зберігаються контракти параметрів відповідної UO-команди; Print/Msg/Say/ConsolePrint/TextPrint об'єднують залишок рядка в текст. Для точних C#-типів та виразів використовуйте прямий виклик на кшталт UO.UseSkill("Hiding"). Невідома команда, невідповідні аргументи або лапки можуть викликати виняток, що перехоплюється try/catch.
- Псевдонім консолі: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Використовувати обрану навичку - прямий скрипт

**Параметри та порядок виконання:**

- Hiding - єдиний аргумент "UseSkill". При вході у світ клієнт надсилає запит використання навички; успіх приховування визначає сервер. Та ж операція прямим викликом: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Надіслати рядкову мітку локальній процедурі — функція сценарію

**Параметри та порядок виконання:**

- SelectSavedRoute визначено нижче та записує назву вибраного маршруту. Лапки навколо 00123 зберігають провідні нулі. Exec запускає зареєстрований делегат асинхронно. Цикл з FunRunning та WaitAsync явно очікує його закінчення, потім сценарій повертає рядок 00123. Це навчальне збереження імені, а чи не команда руху.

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

### 3. Запустити окремого спостерігача – клас сценарію

**Параметри та порядок виконання:**

- Запускайте цей C#-скрипт: RegisterRoutine пов'язує ім'я WeightWatch з оголошеною функцією поточного виконання. exec WeightWatch запускає три виміри ваги з інтервалом 1000 мс і не чекає їх завершення. Основний скрипт залишається активним, доки працює локальний помічник; помічник не має окремого індексу менеджера. Якщо завдання вже на паузі, повторний Exec її не відновлює.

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

### 4. Завантажити скрипт із папки з пробілами — прямий скрипт

**Параметри та порядок виконання:**

- Замініть шлях існуючим C#-файлом зі своєю процедурою Main. startscript завантажує файл та запитує запуск Main. Лапки належать текстовій команді; зворотні сліші шляхи зберігаються. Помилки запуску дивіться в IDE, оскільки Exec не повертає підтвердження.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
