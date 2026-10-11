[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Змінює межу історії журналів клієнта, що зберігається.

## Параметри

- `newLength` — Число записів, що перетворюється на int. Runtime обмежує знизу до 1; JournalManager обмежує зверху Constants.MAX_JOURNAL_HISTORY_COUNT.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Зберігає state.JournalLength, потім викликає SetJournalLength. JournalManager зменшує існуючу історію, видаляючи найстаріші записи до нового ліміту. Відфільтровані записи та відображення журналу – окремі механізми.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Історія на 100 записів - прямий скрипт

**Параметри та порядок виконання:**

- Нова межа обмежує кількість записів, що зберігаються.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Мінімальна історія – функція сценарію

**Параметри та порядок виконання:**

- При зменшенні ліміту старі записи видаляються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Нульове введення - клас сценарію

**Параметри та порядок виконання:**

- Нуль нормалізується в 1, а не очищає журнал.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
