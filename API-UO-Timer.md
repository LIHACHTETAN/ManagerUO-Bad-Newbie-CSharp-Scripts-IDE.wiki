[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Timer();
```

Читає час роботи поточного runtime в десятих частках секунди. Підходить для власних затримок та позначок дій.

## Параметри

Параметрів немає.

## Повернене значення

int 0..2147483647; одиниця - 100 мс. При 399 мс повернеться 3. Це показує годинник, а не true/false і не залишок перезаряджання.

## Поведінка

- Параметрів немає, форм із аргументами немає. Порожні дужки лише читають час: виклик не чекає, не запускає таймер та не відправляє пакети у гру.
- Початок відліку належить цьому екземпляру runtime. Нова запущена процедура може отримати новий годинник; не можна порівнювати значення різних запусків або зберігати їх як абсолютну дату. Під час UO.Wait та паузи скрипту реальний час продовжує йти.
- Дробна частина десятих відкидається. Приблизно через 2485.5 діб число досягає 2147483647 і залишається таким, не переповнюючись.
- Це ваша затримка, а не серверна перезарядка навички/заклинання та не підтвердження успіху. Команда не дозволяє обходити обмеження сервера на рух, заклинання чи скрипти.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Виміряти тривалість операції - прямий скрипт

**Параметри та порядок виконання:**

- WaitAsync(250) запитує 250 мс; фактична затримка може бути більшою. Різниця двох позначок поділяється на 10.0 для отримання секунд. Крок показань UO.Timer - 100 мс.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Обмежити очікування вже запрошеного прицілу трьома секундами – функція сценарію

**Параметри та порядок виконання:**

- Межа 30 задана в одиницях цієї функції. UO.Wait(50) звільняє виконання між перевірками. UO.Targeting читає наявність прицілу; приклад не кастує і вибирає мету. Якщо приціл з'явився, цикл закінчується.
- Додаткова перевірка верхньої межі завершує очікування навіть при лічильнику, що зупинився на межі int. Статус прицілу читається повторно та може змінитися між читаннями.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Власна функція інтервалу між спробами – клас сценарію.

**Параметри та порядок виконання:**

- IntervalPassed(started,current,interval) повністю визначена під Main. interval=5 — половина секунди в одиницях цього годинника. Негативний інтервал, зворотний хід та int на верхньому кордоні дають false; точне досягнення інтервалу дає true.
- Це ваша затримка, а не серверна перезарядка навички/заклинання та не підтвердження успіху. Команда не дозволяє обходити обмеження сервера на рух, заклинання чи скрипти.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
