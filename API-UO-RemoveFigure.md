[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Видаляє локальну фігуру карти за її ID.

## Параметри

- `FigureID` — int ID, повернутий AddFigure. Це не serial предмета та не ID gump.

## Повернене значення

int — результат bridge.RemoveMapFigure: 1/0 за наявності віддаленої фігури. Runtime-запис видаляється незалежно від результату bridge.

## Поведінка

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.
- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.
- WorldMapGump зберігає малюнки у статичному словнику процесу. Звичайні скрипти/чат/макроси одного світу/профілю використовують загальний GetPersistentState та лічильник ID; окремі процеси Manager не ділять малюнки. World.Clear/YokoScripts.Clear та завантаження стану профілю не очищають і не відновлюють цей словник (loader відновлює тільки UserStatics). Тому малюнки можуть пережити зміну світу/профілю в тому самому процесі з урахуванням worldNum; новий стан може повторно виділити вже існуючий ID малюнка. ClearFigures явно очищає малюнки та записи поточного стану. Успіх - запис/видалення даних, не доказ показу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Видаляє локальну фігуру карти за її ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
