[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetScriptState(object? arg0);
```

Читає стан виконання за індексом.

## Параметри

- `ScriptIndex` — Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

## Повернене значення

int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.

## Поведінка

- Враховуються виконувані та призупинені запуски; завершені та отримані запит скасування виключаються. Скрипт, що працює, зазвичай враховує і себе. Просто завантажена вкладка IDE запуск не вважається.
- Індекси – поточні позиції у порядку запуску. Запуск/зупинка скриптів може зрушити позиції. Різні дзвінки не утворюють загальний атомарний знімок; перед наступною командою керування перечитайте список.
- "GetScriptsList" дає індекси, "GetScriptsCount" - кількість, "GetScriptState" - код з трьох станів. Не підміняйте одне одним і не вважайте будь-який ненульовий результат true.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перший виклик і результат – прямий скрипт

**Параметри та порядок виконання:**

- Запускайте наведений C#-скрипт. Число 0, де воно передано, позначає індекс; порожні дужки означають відсутність аргументів. Текст Print – лише повідомлення прикладу.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2. Використання в циклі чи умові – функція сценарію

**Параметри та порядок виконання:**

- Це окремий приклад спільного використання команд. Індексація масиву починається з нуля; перед зверненням перевіряйте довжину. UO.Wait(250), де він використовується, чекає 250 мілісекунд.
- Враховується ручна/налагоджувальна пауза та налаштована пауза при вимкненні. Стан 1 не гарантує, що скрипт прямо зараз витрачає процесор або отримує дані сервера.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
- Обов'язковий ScriptIndex — ціле число, індекс з нуля зі свіжого GetScriptsList. Для негативного або відсутнього індексу повертається описаний порожній/невідомий результат. Не передавайте serial предмета, ім'я процедури або ID запуску з IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Під Main наведено функцію повністю. Її параметри та результат пояснюються окремо від API-команди, яку вона викликає.
- "IsScriptActive" перетворює "1" і "2" в true, а "0" в false. Сама GetScriptState, як і раніше, повертає числовий код стану.
- int — код стану: 0 = ні/невідомо, 1 = виконується, 2 = пауза. Це не bool: явно порівнюйте з 1 або 2.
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
