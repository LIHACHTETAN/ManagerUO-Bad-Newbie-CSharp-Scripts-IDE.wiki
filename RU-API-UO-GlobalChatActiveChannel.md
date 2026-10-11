[Українська](API-UO-GlobalChatActiveChannel) · [Русский](RU-API-UO-GlobalChatActiveChannel) · [English](EN-API-UO-GlobalChatActiveChannel) · [Deutsch](DE-API-UO-GlobalChatActiveChannel) · [Français](FR-API-UO-GlobalChatActiveChannel) · [Italiano](IT-API-UO-GlobalChatActiveChannel) · [Español](ES-API-UO-GlobalChatActiveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatActiveChannel) · [日本語](JA-API-UO-GlobalChatActiveChannel) · [한국어](KO-API-UO-GlobalChatActiveChannel)

# UO.GlobalChatActiveChannel

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Читает ChatManager.CurrentChannelName.

## Параметры

Параметров нет.

## Возвращает

string — CurrentChannelName либо пустая строка, если канал не выбран.

## Поведение

- Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
