[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер.

## Параметры

- `UserName` — имя отправителя журнала. Пустое или состоящее из пробелов значение игнорируется; пробелы по краям удаляются.

## Возвращает

`void`. Команда не возвращает признак успешного добавления.

## Поведение

- Сравнение имени отправителя выполняется без учёта регистра. Сообщения от совпавшего имени скрываются локальным фильтром журнала; это не блокировка игрока на сервере. `UO.ClearChatUserIgnore()` очищает весь локальный список имён. Очистка фильтра не восстанавливает записи, уже исключённые из отображения.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Скрывать новые записи журнала от этого имени в текущем клиенте. — прямой скрипт

**Параметры и ход выполнения:**

- Скрывать новые записи журнала от этого имени в текущем клиенте.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. Передать имя через строковую переменную. — функция сценария

**Параметры и ход выполнения:**

- Передать имя через строковую переменную.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. Добавить два имени в локальный фильтр; вызов не блокирует их на сервере. — класс сценария

**Параметры и ход выполнения:**

- Добавить два имени в локальный фильтр; вызов не блокирует их на сервере.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
