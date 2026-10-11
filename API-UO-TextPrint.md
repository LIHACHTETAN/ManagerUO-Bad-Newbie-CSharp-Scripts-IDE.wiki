[Українська](API-UO-TextPrint) · [Русский](RU-API-UO-TextPrint) · [English](EN-API-UO-TextPrint) · [Deutsch](DE-API-UO-TextPrint) · [Français](FR-API-UO-TextPrint) · [Italiano](IT-API-UO-TextPrint) · [Español](ES-API-UO-TextPrint) · [繁體中文](ZH-TW-API-UO-TextPrint) · [日本語](JA-API-UO-TextPrint) · [한국어](KO-API-UO-TextPrint)

# UO.TextPrint

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.TextPrint(object? arg0);
```

Додає рядок до локального текстового вікна та відкриває його.

## Параметри

- `text` — Текст через ToString; зберігається як переданий.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- При ліміті MaxTextWindowLines=2000 видаляє старі рядки, потім додає text або порожній рядок, задає _textWindowOpen=true і показує вікно. Це не UO.Print у журнал і не мова серверу.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Додає рядок до локального текстового вікна та відкриває його.

```csharp
UO.TextPrint("Example");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- При ліміті MaxTextWindowLines=2000 видаляє старі рядки, потім додає text або порожній рядок, задає _textWindowOpen=true і показує вікно. Це не UO.Print у журнал і не мова серверу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```
