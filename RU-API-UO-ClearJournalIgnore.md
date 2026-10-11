[Українська](API-UO-ClearJournalIgnore) · [Русский](RU-API-UO-ClearJournalIgnore) · [English](EN-API-UO-ClearJournalIgnore) · [Deutsch](DE-API-UO-ClearJournalIgnore) · [Français](FR-API-UO-ClearJournalIgnore) · [Italiano](IT-API-UO-ClearJournalIgnore) · [Español](ES-API-UO-ClearJournalIgnore) · [繁體中文](ZH-TW-API-UO-ClearJournalIgnore) · [日本語](JA-API-UO-ClearJournalIgnore) · [한국어](KO-API-UO-ClearJournalIgnore)

# UO.ClearJournalIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearJournalIgnore();
```

Удаляет все текстовые фильтры JournalManager.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Удаление фильтров не удаляет историю и не отменяет фильтры имён AddChatUserIgnore.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все текстовые фильтры JournalManager.

```csharp
UO.ClearJournalIgnore();
```

### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Снова разрешить отображение текста You see.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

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
