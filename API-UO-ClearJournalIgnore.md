[Українська](API-UO-ClearJournalIgnore) · [Русский](RU-API-UO-ClearJournalIgnore) · [English](EN-API-UO-ClearJournalIgnore) · [Deutsch](DE-API-UO-ClearJournalIgnore) · [Français](FR-API-UO-ClearJournalIgnore) · [Italiano](IT-API-UO-ClearJournalIgnore) · [Español](ES-API-UO-ClearJournalIgnore) · [繁體中文](ZH-TW-API-UO-ClearJournalIgnore) · [日本語](JA-API-UO-ClearJournalIgnore) · [한국어](KO-API-UO-ClearJournalIgnore)

# UO.ClearJournalIgnore

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearJournalIgnore();
```

Видаляє всі текстові фільтри JournalManager.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Видалення фільтрів не видаляє історію та не скасовує фільтри імен AddChatUserIgnore.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє всі текстові фільтри JournalManager.

```csharp
UO.ClearJournalIgnore();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Знову дозволити відображати текст You see.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```
