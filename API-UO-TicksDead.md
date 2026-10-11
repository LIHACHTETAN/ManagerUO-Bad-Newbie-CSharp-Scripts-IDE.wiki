[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.TicksDead();
```

Читає чи вперше встановлює позначку поміченої смерті.

## Параметри

Параметрів немає.

## Повернене значення

int - UO.Timer в десятих секунди від старту runtime, спочатку 0. Чи не число смертей і не тривалість смерті.

## Поведінка

- При кожному дзвінку, якщо bridge.Dead()!=0 та ticksDead==0, зберігає Timer(). Інакше повертає колишнє ticksDead. Після пожвавлення поле цим способом не скидається.
- Це позначка першого дзвінка TicksDead під час поміченої смерті, не точний час серверної події. У першій десятій секунді значення 0 може бути встановлене повторно.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає чи вперше встановлює позначку поміченої смерті.

```csharp
UO.Print(UO.TicksDead());
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- При кожному дзвінку, якщо bridge.Dead()!=0 та ticksDead==0, зберігає Timer(). Інакше повертає колишнє ticksDead. Після пожвавлення поле цим способом не скидається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це позначка першого дзвінка TicksDead під час поміченої смерті, не точний час серверної події. У першій десятій секунді значення 0 може бути встановлене повторно.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
