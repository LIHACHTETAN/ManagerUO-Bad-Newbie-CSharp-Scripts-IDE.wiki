[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Time();
```

Читає місцеву добу комп'ютера числом HHMMSS. Зручна для вибору дозволеного часу, не для вимірювання тривалості.

## Параметри

Параметрів немає.

## Повернене значення

int HHMMSS, 0..235959 з допустимими хвилинами та секундами. 07:29:35 -> 72935; опівночі -> 0. Нуль - допустимий час, а не помилка і не логічний прапор false.

## Поведінка

- Параметрів немає, форм із аргументами немає. Порожні дужки лише читають час: виклик не чекає, не запускає таймер та не відправляє пакети у гру.
- RealTimeSource.Now читає DateTime.Now: місцеву дату/час комп'ютера, не UTC, не час шарду та не ігровий годинник. Часовий пояс, літній час та ручний переведення годинника впливають на результат. Кожен дзвінок фіксує окремий момент.
- Початкові нулі не зберігаються, мілісекунд немає. Чисельно ?13:00:00? мінус ?12:59:59? дає ?4041?, хоча пройшла одна секунда. Опівночі значення знову стає нулем.
- Не віднімайте календарні коди для розрахунку затримки. Використовуйте Timer() та дві позначки одного запуску. Календарний годинник може перевестися назад.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати окремі поля часу – прямий скрипт

**Параметри та порядок виконання:**

- stamp читається один раз, щоб не змішати різні секунди. Int(stamp/10000) - годинник; Int(stamp/100) MOD 100 - хвилини; MOD 100 - секунди. Простий рядок не доповнює поля нулями.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2. Дозволити серію лише у вечірньому інтервалі – функція сценарію

**Параметри та порядок виконання:**

- 180000 - 18:00:00 включно; 220000 — 22:00:00 не включно. Одна перевірка вирішує, чи продовжувати Main. Розклад не реєструється, серія автоматично не запускається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Врахувати інтервал через північ — клас сценарію

**Параметри та порядок виконання:**

- ClockInWindow(stamp,first,last) приймає допустимі HHMMSS. 230000..20000 означає від 23:00 включно до 02:00 не включно: OR враховує північ. Рівні межі означають пустий інтервал. У тихий період Main завершується; функцію наведено цілком.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
