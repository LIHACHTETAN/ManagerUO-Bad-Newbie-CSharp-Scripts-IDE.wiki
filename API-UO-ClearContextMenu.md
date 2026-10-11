[Українська](API-UO-ClearContextMenu) · [Русский](RU-API-UO-ClearContextMenu) · [English](EN-API-UO-ClearContextMenu) · [Deutsch](DE-API-UO-ClearContextMenu) · [Français](FR-API-UO-ClearContextMenu) · [Italiano](IT-API-UO-ClearContextMenu) · [Español](ES-API-UO-ClearContextMenu) · [繁體中文](ZH-TW-API-UO-ClearContextMenu) · [日本語](JA-API-UO-ClearContextMenu) · [한국어](KO-API-UO-ClearContextMenu)

# UO.ClearContextMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearContextMenu();
```

Видаляє поточну локальну модель контекстного меню.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Викликає Dispose у ServerMenus.Context, якщо модель є; нове серверне меню може з'явитись після наступного запиту. Це не CloseMenu.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє поточну локальну модель контекстного меню.

```csharp
UO.ClearContextMenu();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Зняти локальне контекстне меню після прочитання знімка.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```
