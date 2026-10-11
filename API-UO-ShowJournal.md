[Українська](API-UO-ShowJournal) · [Русский](RU-API-UO-ShowJournal) · [English](EN-API-UO-ShowJournal) · [Deutsch](DE-API-UO-ShowJournal) · [Français](FR-API-UO-ShowJournal) · [Italiano](IT-API-UO-ShowJournal) · [Español](ES-API-UO-ShowJournal) · [繁體中文](ZH-TW-API-UO-ShowJournal) · [日本語](JA-API-UO-ShowJournal) · [한국어](KO-API-UO-ShowJournal)

# UO.ShowJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ShowJournal();
```

Відкриває локальне вікно журналу клієнта.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ShowJournal викликає GameActions.OpenJournal(_world). Записи не очищаються та текст серверу не надсилається.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відкриває локальне вікно журналу клієнта.

```csharp
UO.ShowJournal();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ShowJournal викликає GameActions.OpenJournal(_world). Записи не очищаються та текст серверу не надсилається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Journal example");
    UO.ShowJournal();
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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```
