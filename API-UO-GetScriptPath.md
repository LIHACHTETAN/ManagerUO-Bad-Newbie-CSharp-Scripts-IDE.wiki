[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetScriptPath(object? arg0);
```

Читає шлях вихідного файлу активного запуску.

## Параметри

- `ScriptIndex` — Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

## Повернене значення

string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.

## Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- ScriptIndex=0 вибирає перший поточний запуск. Результат указує його вихідник; команда не відкриває, не зберігає та не запускає цей файл.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- ReadScriptPath підставляє параметр fallback тільки при порожньому шляху. Це окрема функція, а не нове навантаження GetScriptPath.
- string: збережений шлях вихідного файлу чи " " , якщо індексу немає. При запуску файлу зазвичай повний шлях; у команди або вихідного файлу в пам'яті звичайного файлу може не бути.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
