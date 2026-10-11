[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.

## Параметры

- `Convert.ToString` — непустой текстовый фрагмент для поиска в тексте записи журнала.

## Возвращает

`void`. Команда не возвращает число совпадений.

## Поведение

- Текст обрезается по краям; пустая строка не добавляется. При проверке записи поиск подстроки выполняется без учёта регистра. Совпавшая запись скрывается локально в журнале клиента; сервер не получает фильтр. `UO.ClearJournalIgnore()` очищает все добавленные текстовые фильтры. Уже отображённые записи не восстанавливаются при очистке.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Скрывать новые записи, содержащие эту фразу. — прямой скрипт

**Параметры и ход выполнения:**

- Скрывать новые записи, содержащие эту фразу.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. Фильтр ищет подстроку без учёта регистра. — функция сценария

**Параметры и ход выполнения:**

- Фильтр ищет подстроку без учёта регистра.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Несколько вызовов добавляют независимые текстовые фильтры. — класс сценария

**Параметры и ход выполнения:**

- Несколько вызовов добавляют независимые текстовые фильтры.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
