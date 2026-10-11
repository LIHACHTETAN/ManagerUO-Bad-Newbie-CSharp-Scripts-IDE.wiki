[Українська](API-UO-Shop) · [Русский](RU-API-UO-Shop) · [English](EN-API-UO-Shop) · [Deutsch](DE-API-UO-Shop) · [Français](FR-API-UO-Shop) · [Italiano](IT-API-UO-Shop) · [Español](ES-API-UO-Shop) · [繁體中文](ZH-TW-API-UO-Shop) · [日本語](JA-API-UO-Shop) · [한국어](KO-API-UO-Shop)

# UO.Shop

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Shop();
```

Друкує локальний перелік торгових рядків.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias читає bridge.GetShopList і з'єднує рядки через "|" для SystemMessage. Меню продавця не відкривається, купівля/продаж не виконується.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує локальний перелік торгових рядків.

```csharp
UO.Shop();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias читає bridge.GetShopList і з'єднує рядки через "|" для SystemMessage. Меню продавця не відкривається, купівля/продаж не виконується.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```
