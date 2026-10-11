[Українська](API-UO-GlobalChatChannelsList) · [Русский](RU-API-UO-GlobalChatChannelsList) · [English](EN-API-UO-GlobalChatChannelsList) · [Deutsch](DE-API-UO-GlobalChatChannelsList) · [Français](FR-API-UO-GlobalChatChannelsList) · [Italiano](IT-API-UO-GlobalChatChannelsList) · [Español](ES-API-UO-GlobalChatChannelsList) · [繁體中文](ZH-TW-API-UO-GlobalChatChannelsList) · [日本語](JA-API-UO-GlobalChatChannelsList) · [한국어](KO-API-UO-GlobalChatChannelsList)

# UO.GlobalChatChannelsList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

## Параметры

Параметров нет.

## Возвращает

Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой массив.

## Поведение

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
