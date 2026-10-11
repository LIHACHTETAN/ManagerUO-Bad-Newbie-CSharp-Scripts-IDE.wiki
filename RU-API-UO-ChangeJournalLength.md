[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Меняет предел сохраняемой истории журналов клиента.

## Параметры

- `newLength` — Число записей, преобразуемое в int. Runtime ограничивает снизу до 1; JournalManager ограничивает сверху Constants.MAX_JOURNAL_HISTORY_COUNT.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Сохраняет state.JournalLength, затем вызывает SetJournalLength. JournalManager уменьшает существующую историю, удаляя самые старые записи до нового лимита. Отфильтрованные записи и отображение журнала — отдельные механизмы.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. История на 100 записей — прямой скрипт

**Параметры и ход выполнения:**

- Новый предел ограничивает число сохраняемых записей.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Минимальная история — функция сценария

**Параметры и ход выполнения:**

- При уменьшении лимита старые записи удаляются.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Нулевой ввод — класс сценария

**Параметры и ход выполнения:**

- Ноль нормализуется в 1, а не очищает журнал.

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
