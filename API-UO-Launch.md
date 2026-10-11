[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Параметри

- `file` — Обов'язковий шлях/ім'я програми чи документа; перетворюється на текст, крайні прогалини видаляються. Порожнє значення дає 0 та повідомлення про помилку. Для точного вибору програми скористайтеся повним шляхом; зовнішні лапки до самого файлу додавати не потрібно.
- `workingDirectory` — необов'язкова робоча папка процесу. Під час пропуску або порожнього рядка береться папка поточного скрипту. Якщо runtime немає такої папки, bridge використовує поточну робочу папку клієнта. Це не завжди папка гри або EXE клієнта.
- `hidden` — Необов'язкове логічне значення за промовчанням false. true відключає відкриття через оболонку ОС та запитує запуск без вікна консолі; потрібен виконуваний файл. false дозволяє асоціації документів. Сама GUI-програма все одно може показати своє вікно.

## Повернене значення

int: 1 (true), якщо Process.Start повернув об'єкт процесу; інакше 0 (false). У C# перевіряйте result == 1 або result != 0; int не можна безпосередньо порівнювати з true. Це не PID, не код завершення та не підтвердження виконання роботи. При виключенні виводиться помилка та повертається 0. При відкритті документа через працюючу програму ОС іноді не повертає новий процес: 0 у разі не доводить, що документ не відкрився.

## Поведінка

- Допустимі лише перевантаження від одного до чотирьох аргументів у зазначеному порядку. Щоб встановити hidden і залишити робочу папку за промовчанням, передайте порожній рядок третім аргументом. Перетворення file/parameters/workingDirectory на текст не перевіряють існування файлу заздалегідь.
- Типова папка визначається поточним виконуваним скриптом. При hidden=true відносний шлях програми спочатку перевіряється щодо workingDirectory. Пошук неповного імені ОС та асоціації залежить від системи; повний шлях усуває неоднозначність. Якщо робоча папка або програма недоступні, запуск може завершитися помилкою.
- Зовнішній процес працює незалежно. Launch не чекає на його завершення, не читає stdout/stderr і не завершує його при зупинці скрипта. true для hidden – запит способу запуску, а не гарантія невидимості будь-яких вікон. Об'єкт Process після звільнення запиту; сама запущена програма продовжує працювати.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Відкрити готовий звіт про видобуток — прямий скрипт

**Параметри та порядок виконання:**

- Покладіть існуючий loot-report.txt поряд зі скриптом. ОС відкриває його програмою, призначеною для .txt. Main повертає результат запиту Launch, а не вміст звіту та не підтвердження його прочитання.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Передати редактору шлях із пробілами – функція сценарію

**Параметри та порядок виконання:**

- Папка та звіт повинні існувати; замініть їх своїми. Chr(34) укладає повний шлях звіту в подвійні лапки всередині arguments. notepad.exe має бути доступний системі. false дозволяє звичайне вікно редактора.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Підготувати список локальних журналів без вікна консолі – клас сценарію

**Параметри та порядок виконання:**

- Приклад Windows запускає вбудовану cmd.exe. У папці скрипта створюється або перезаписується log-files.txt зі списком *.log. Порожній третій аргумент зберігає папку скрипта, true приховує консоль. true з Main означає лише запуск: файл може бути ще не готовий, а відсутність *.log або помилка утиліти не змінюють вже отриманий результат Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
