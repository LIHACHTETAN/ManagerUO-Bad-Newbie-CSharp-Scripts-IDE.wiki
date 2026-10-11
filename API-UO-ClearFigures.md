[Українська](API-UO-ClearFigures) · [Русский](RU-API-UO-ClearFigures) · [English](EN-API-UO-ClearFigures) · [Deutsch](DE-API-UO-ClearFigures) · [Français](FR-API-UO-ClearFigures) · [Italiano](IT-API-UO-ClearFigures) · [Español](ES-API-UO-ClearFigures) · [繁體中文](ZH-TW-API-UO-ClearFigures) · [日本語](JA-API-UO-ClearFigures) · [한국어](KO-API-UO-ClearFigures)

# UO.ClearFigures

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearFigures();
```

Видаляє всі користувача фігури карти та їх записи runtime.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Очищає WorldMapGump.ClearYokoMapFigures та state.MapFigures. Базова карта та UserStatics не змінюються.
- ClearYokoMapFigures очищає статичну колекцію WorldMapGump у процесі, потім команда очищає MapFigures свого runtime state. Ця область очищення визначається загальною клієнтською колекцією, а не тільки ім'ям скрипта, що викликає.
- Звичайні мітки користувача картки (userMarkers.usr) зберігаються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє всі користувача фігури карти та їх записи runtime.

```csharp
UO.ClearFigures();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Створити локальну фігуру поточної карти, потім видалити всі фігури користувача.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```
