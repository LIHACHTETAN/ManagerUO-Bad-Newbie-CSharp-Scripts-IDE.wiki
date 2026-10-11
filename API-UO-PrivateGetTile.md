[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Шукає перший graphic у заданому діапазоні у локальній клітині.

## Параметри

- `x` - int світові координати поточної карти.
- `y` - int світові координати поточної карти.
- `unknown` — Legacy-параметр int зберігається в синтаксисі, але bridge його не використовує.
- `minTile` - int включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.
- `maxTile` - int включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.

## Повернене значення

string "0xXXXX" першого відповідного graphic; "0x0000" - немає збігу або карта не завантажена. Справжній graphic=0 також має цю виставу.

## Поведінка

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти та порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує лише Static і не враховує hue/висоти.
- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає перший graphic у заданому діапазоні у локальній клітині.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти та порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує лише Static і не враховує hue/висоти.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
