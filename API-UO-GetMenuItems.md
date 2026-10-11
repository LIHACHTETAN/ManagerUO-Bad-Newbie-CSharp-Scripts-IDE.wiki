[Українська](API-UO-GetMenuItems) · [Русский](RU-API-UO-GetMenuItems) · [English](EN-API-UO-GetMenuItems) · [Deutsch](DE-API-UO-GetMenuItems) · [Français](FR-API-UO-GetMenuItems) · [Italiano](IT-API-UO-GetMenuItems) · [Español](ES-API-UO-GetMenuItems) · [繁體中文](ZH-TW-API-UO-GetMenuItems) · [日本語](JA-API-UO-GetMenuItems) · [한국어](KO-API-UO-GetMenuItems)

# UO.GetMenuItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetMenuItems(object? arg0);
```

Читає пункти відкритого старого серверного меню.

## Параметри

- `Caption` — Підстроювання заголовка старого серверного меню; пошук OrdinalIgnoreCase. Порожній рядок відповідає будь-якому заголовку.

## Повернене значення

Array рядків. Рядки імен/описів пунктів GetYokoItems. Відсутнє потрібне меню дає порожній масив.

## Поведінка

- Вибирається останнє не-Disposed меню з підрядком заголовка. Команда не відкриває меню, не ставить hook та не вибирає пункт. Це не контекстне меню та не звичайний серверний gump.
- Порядок відповідає пунктам моделі. Список є знімком; наступні зміни меню не оновлюють збережений масив.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести всі пункти - прямий скрипт

**Параметри та порядок виконання:**

- Порожній масив безпечно обробляється циклом.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Перший пункт – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 читається лише після перевірки розміру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти знімок перед закриттям – клас сценарію

**Параметри та порядок виконання:**

- Масив залишається доступним після скасування серверного меню.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
