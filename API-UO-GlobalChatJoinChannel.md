[Українська](API-UO-GlobalChatJoinChannel) · [Русский](RU-API-UO-GlobalChatJoinChannel) · [English](EN-API-UO-GlobalChatJoinChannel) · [Deutsch](DE-API-UO-GlobalChatJoinChannel) · [Français](FR-API-UO-GlobalChatJoinChannel) · [Italiano](IT-API-UO-GlobalChatJoinChannel) · [Español](ES-API-UO-GlobalChatJoinChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatJoinChannel) · [日本語](JA-API-UO-GlobalChatJoinChannel) · [한국어](KO-API-UO-GlobalChatJoinChannel)

# UO.GlobalChatJoinChannel

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

Запитує вхід до каналу глобального чату.

## Параметри

- `ChName` — Текст через ToString; зберігається як переданий.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вхід до каналу глобального чату.

```csharp
UO.GlobalChatJoinChannel("General");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.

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
