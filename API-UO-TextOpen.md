[Українська](API-UO-TextOpen) · [Русский](RU-API-UO-TextOpen) · [English](EN-API-UO-TextOpen) · [Deutsch](DE-API-UO-TextOpen) · [Français](FR-API-UO-TextOpen) · [Italiano](IT-API-UO-TextOpen) · [Español](ES-API-UO-TextOpen) · [繁體中文](ZH-TW-API-UO-TextOpen) · [日本語](JA-API-UO-TextOpen) · [한국어](KO-API-UO-TextOpen)

# UO.TextOpen

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.TextOpen();
```

Відкриває локальне вікно тексту.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Зберігає _textWindowOpen=true і викликає YokoTextWindowGump.Show з поточним _textWindow. Буфер не очищується; повторне відкриття показує накопичені рядки.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відкриває локальне вікно тексту.

```csharp
UO.TextOpen();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Зберігає _textWindowOpen=true і викликає YokoTextWindowGump.Show з поточним _textWindow. Буфер не очищується; повторне відкриття показує накопичені рядки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```
