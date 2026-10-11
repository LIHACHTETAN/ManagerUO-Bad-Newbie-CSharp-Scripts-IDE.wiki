[Українська](API-UO-IsTreeTile) · [Русский](RU-API-UO-IsTreeTile) · [English](EN-API-UO-IsTreeTile) · [Deutsch](DE-API-UO-IsTreeTile) · [Français](FR-API-UO-IsTreeTile) · [Italiano](IT-API-UO-IsTreeTile) · [Español](ES-API-UO-IsTreeTile) · [繁體中文](ZH-TW-API-UO-IsTreeTile) · [日本語](JA-API-UO-IsTreeTile) · [한국어](KO-API-UO-IsTreeTile)

# UO.IsTreeTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.IsTreeTile(object? arg0, object? arg1);
```

Перевіряє ознаки клітини за локальними даними картки.

## Параметри

- `x` - int X клітини поточної карти; світова координата, що не екранний піксель.
- `y` - int Y клітини поточної карти; світова координата, що не екранний піксель.

## Повернене значення

Числовий прапор int: 1 - знайдений об'єкт, що відповідає умові; 0 — такого об'єкта немає або клітка/картка недоступна.

## Поведінка

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsTreeTile: Static/Multi, розпізнаний StaticFilters.IsTree.
- Перевірка описує локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Перевіряє ознаки клітини за локальними даними картки.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- AnyTileAt обходить TNext-ланцюжок завантаженої клітини. Умова IsTreeTile: Static/Multi, розпізнаний StaticFilters.IsTree.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Перевірка описує локальні tiledata/фільтри. Вона не обіцяє наявність ресурсу, що добувається, прохідність, дальність або дозвіл сервера на видобуток.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```
