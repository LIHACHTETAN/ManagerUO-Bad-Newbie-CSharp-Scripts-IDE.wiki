[Українська](API-UO-MoverStop) · [Русский](RU-API-UO-MoverStop) · [English](EN-API-UO-MoverStop) · [Deutsch](DE-API-UO-MoverStop) · [Français](FR-API-UO-MoverStop) · [Italiano](IT-API-UO-MoverStop) · [Español](ES-API-UO-MoverStop) · [繁體中文](ZH-TW-API-UO-MoverStop) · [日本語](JA-API-UO-MoverStop) · [한국어](KO-API-UO-MoverStop)

# UO.MoverStop

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.MoverStop();
```

Зупиняє автоматичний маршрут Pathfinder.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Знімає локальний автоматичний рух. Вже надіслані кроки та серверні підтвердження не відгукуються.
- Це не TerminateAll: виконання інших рядків скрипту та інших процедур продовжується.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зняти маршрут – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Команда не повертає коду успіху.

```csharp
UO.MoverStop();
```

### 2. Зупинити лише за активного маршруту — функція сценарію

**Параметри та порядок виконання:**

- Move() читає автоматичний рух.
- Print – локальне повідомлення скрипта; воно не є підтвердженням сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Припинити рух та перевірити позицію – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=100 мс дає клієнту обробити чергові події.
- Після зупинки координати читаються окремо; затримка не гарантує отримання всіх підтверджень мережі.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
