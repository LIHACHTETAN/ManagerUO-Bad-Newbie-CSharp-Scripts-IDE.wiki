[Українська](API-UO-GlobalChatSendMsg) · [Русский](RU-API-UO-GlobalChatSendMsg) · [English](EN-API-UO-GlobalChatSendMsg) · [Deutsch](DE-API-UO-GlobalChatSendMsg) · [Français](FR-API-UO-GlobalChatSendMsg) · [Italiano](IT-API-UO-GlobalChatSendMsg) · [Español](ES-API-UO-GlobalChatSendMsg) · [繁體中文](ZH-TW-API-UO-GlobalChatSendMsg) · [日本語](JA-API-UO-GlobalChatSendMsg) · [한국어](KO-API-UO-GlobalChatSendMsg)

# UO.GlobalChatSendMsg

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.GlobalChatSendMsg(object? arg0);
```

Надсилає повідомлення до глобального чату.

## Параметри

- `MsgText` — Текст через ToString; зберігається як переданий.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає повідомлення до глобального чату.

```csharp
UO.GlobalChatSendMsg("Hello");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
