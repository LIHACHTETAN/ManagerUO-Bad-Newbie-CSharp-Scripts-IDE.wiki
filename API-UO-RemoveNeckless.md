[Українська](API-UO-RemoveNeckless) · [Русский](RU-API-UO-RemoveNeckless) · [English](EN-API-UO-RemoveNeckless) · [Deutsch](DE-API-UO-RemoveNeckless) · [Français](FR-API-UO-RemoveNeckless) · [Italiano](IT-API-UO-RemoveNeckless) · [Español](ES-API-UO-RemoveNeckless) · [繁體中文](ZH-TW-API-UO-RemoveNeckless) · [日本語](JA-API-UO-RemoveNeckless) · [한국어](KO-API-UO-RemoveNeckless)

# UO.RemoveNeckless

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.RemoveNeckless();
```

Вимагає зняття предмета з шару Neck.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Neck"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає зняття предмета з шару Neck.

```csharp
UO.RemoveNeckless();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Neck"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```
