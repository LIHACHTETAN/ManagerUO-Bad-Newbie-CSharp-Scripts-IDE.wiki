[Українська](API-UO-SaveHotkeys) · [Русский](RU-API-UO-SaveHotkeys) · [English](EN-API-UO-SaveHotkeys) · [Deutsch](DE-API-UO-SaveHotkeys) · [Français](FR-API-UO-SaveHotkeys) · [Italiano](IT-API-UO-SaveHotkeys) · [Español](ES-API-UO-SaveHotkeys) · [繁體中文](ZH-TW-API-UO-SaveHotkeys) · [日本語](JA-API-UO-SaveHotkeys) · [한국어](KO-API-UO-SaveHotkeys)

# UO.SaveHotkeys

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SaveHotkeys();
```

Зберігає макроси та гарячі клавіші.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- SaveHotkeys викликає _world.Macros.Save через Invoke. Зберігається локальна таблиця макросів поточного профілю.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає макроси та гарячі клавіші.

```csharp
UO.SaveHotkeys();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SaveHotkeys викликає _world.Macros.Save через Invoke. Зберігається локальна таблиця макросів поточного профілю.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```
