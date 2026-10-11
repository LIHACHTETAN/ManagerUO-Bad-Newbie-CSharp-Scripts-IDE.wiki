[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Wait(object? arg0);
```

Зупиняє поточний скрипт на задану кількість мілісекунд. Корисно між повторними перевірками стану, щоб скрипт не крутив безперервний цикл.

## Параметри

- `WaitTimeMS` — Цілі години в мілісекундах: 1000 = одна секунда. Використовуйте 0..2147483647. Це не кількість кроків, не секунди і не тримають підтвердження сервера.

## Повернене значення

void - результату немає. Викликайте окремим рядком. Закінчення затримки не означає, що предмет перемістився, завершення заклинання або з'єднання встановлено: потрібний стан перевіряйте окремо.

## Поведінка

- Нуль не створює реальної затримки та не підходить як пауза у швидкому циклі. Негативний час не означає нескінченність: UO.Wait зводить його до 0; UO.Wait/sleep можуть відхилити його при активному callback, а в клієнтському мосту без них воно не чекає. Для скрипта, що переноситься, використовуйте тільки невід'ємний час.

## Приклад .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.Wait - 1 - прямий скрипт

**Параметри та порядок виконання:**

- 250 - чверть секунди. Наступний рядок виконується після очікування; повідомлення Delay complete — текст прикладу, а чи не повернутий результат.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — функція сценарію

**Параметри та порядок виконання:**

- WaitForOnline повністю оголошено у цьому скрипті. Аргумент 20 означає максимум двадцять пауз по 250 мс. З'єднання перевіряється перед паузами та ще раз після останньої. Помічник повертає стан Connected (1/0); сама команда очікування нічого не повертає та не підключається до сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - клас сценарію

**Параметри та порядок виконання:**

- Цикл робить рівно три читання ваги. Між читаннями є дві паузи по 500 мс, після останньої паузи немає. Повідомлення друкується при першому читанні та зміні ваги. Змінна previous зберігає порівнюване значення, а не налаштовує ігрову вагу.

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
