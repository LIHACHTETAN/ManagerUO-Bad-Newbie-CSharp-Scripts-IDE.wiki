[Українська](API-UO-AddGumpIgnoreByID) · [Русский](RU-API-UO-AddGumpIgnoreByID) · [English](EN-API-UO-AddGumpIgnoreByID) · [Deutsch](DE-API-UO-AddGumpIgnoreByID) · [Français](FR-API-UO-AddGumpIgnoreByID) · [Italiano](IT-API-UO-AddGumpIgnoreByID) · [Español](ES-API-UO-AddGumpIgnoreByID) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreByID) · [日本語](JA-API-UO-AddGumpIgnoreByID) · [한국어](KO-API-UO-AddGumpIgnoreByID)

# UO.AddGumpIgnoreByID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Додає числовий ID gump у локальний список винятків, що використовується `UO.GetGumpInfo`.

## Параметри

- `ID` — числовий ID gump, який повертає `UO.GetGumpInfo`.

## Повернене значення

`void`. Додавання ID не закриває вікно і не підтверджує його обробку сервером.

## Поведінка

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Виключити gump з ID 123 з результату UO.GetGumpInfo. - Прямий скрипт

**Параметри та порядок виконання:**

- Виключити gump з ID 123 з результату UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

### 2. Зберігати ID у змінній, перш ніж додати виняток. - Функція сценарію

**Параметри та порядок виконання:**

- Зберігати ID у змінній, перш ніж додати виняток.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

### 3. Додати кілька ID; кожен виняток діє на GetGumpInfo. - Клас сценарію

**Параметри та порядок виконання:**

- Додати кілька ID; кожен виняток діє на GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```
