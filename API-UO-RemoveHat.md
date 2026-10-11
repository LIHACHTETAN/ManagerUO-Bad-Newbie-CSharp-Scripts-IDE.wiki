[Українська](API-UO-RemoveHat) · [Русский](RU-API-UO-RemoveHat) · [English](EN-API-UO-RemoveHat) · [Deutsch](DE-API-UO-RemoveHat) · [Français](FR-API-UO-RemoveHat) · [Italiano](IT-API-UO-RemoveHat) · [Español](ES-API-UO-RemoveHat) · [繁體中文](ZH-TW-API-UO-RemoveHat) · [日本語](JA-API-UO-RemoveHat) · [한국어](KO-API-UO-RemoveHat)

# UO.RemoveHat

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.RemoveHat();
```

Запитує зняття предмета із шару Hat.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зняття предмета із шару Hat.

```csharp
UO.RemoveHat();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```
