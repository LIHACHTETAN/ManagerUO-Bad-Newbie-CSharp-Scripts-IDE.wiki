[Українська](API-UO-GlobalChatJoinChannel) · [Русский](RU-API-UO-GlobalChatJoinChannel) · [English](EN-API-UO-GlobalChatJoinChannel) · [Deutsch](DE-API-UO-GlobalChatJoinChannel) · [Français](FR-API-UO-GlobalChatJoinChannel) · [Italiano](IT-API-UO-GlobalChatJoinChannel) · [Español](ES-API-UO-GlobalChatJoinChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatJoinChannel) · [日本語](JA-API-UO-GlobalChatJoinChannel) · [한국어](KO-API-UO-GlobalChatJoinChannel)

# UO.GlobalChatJoinChannel

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

Запрашивает вход в канал глобального чата.

## Параметры

- `ChName` — Текст через ToString; сохраняется как передан.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Отправляет Send_ChatJoinCommand с переданным именем канала. Наличие канала и разрешение входа определяет сервер. Имя локального активного канала читается отдельно.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает вход в канал глобального чата.

```csharp
UO.GlobalChatJoinChannel("General");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Отправляет Send_ChatJoinCommand с переданным именем канала. Наличие канала и разрешение входа определяет сервер. Имя локального активного канала читается отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
