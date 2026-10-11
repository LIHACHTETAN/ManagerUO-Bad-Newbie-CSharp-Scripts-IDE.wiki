[Українська](API-UO-ClearInfoWindow) · [Русский](RU-API-UO-ClearInfoWindow) · [English](EN-API-UO-ClearInfoWindow) · [Deutsch](DE-API-UO-ClearInfoWindow) · [Français](FR-API-UO-ClearInfoWindow) · [Italiano](IT-API-UO-ClearInfoWindow) · [Español](ES-API-UO-ClearInfoWindow) · [繁體中文](ZH-TW-API-UO-ClearInfoWindow) · [日本語](JA-API-UO-ClearInfoWindow) · [한국어](KO-API-UO-ClearInfoWindow)

# UO.ClearInfoWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearInfoWindow();
```

Очищає рядки клієнтського текстового вікна.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- TextClear очищує буфер; якщо вікно було відкрито, оновлює його пустим вмістом. Вікно не обов'язково зачиняється.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Очищає рядки клієнтського текстового вікна.

```csharp
UO.ClearInfoWindow();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Очистити раніше доданий рядок текстового вікна.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```
