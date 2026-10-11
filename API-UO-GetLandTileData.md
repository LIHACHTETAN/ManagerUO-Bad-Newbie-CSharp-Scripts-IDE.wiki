[Українська](API-UO-GetLandTileData) · [Русский](RU-API-UO-GetLandTileData) · [English](EN-API-UO-GetLandTileData) · [Deutsch](DE-API-UO-GetLandTileData) · [Français](FR-API-UO-GetLandTileData) · [Italiano](IT-API-UO-GetLandTileData) · [Español](ES-API-UO-GetLandTileData) · [繁體中文](ZH-TW-API-UO-GetLandTileData) · [日本語](JA-API-UO-GetLandTileData) · [한국어](KO-API-UO-GetLandTileData)

# UO.GetLandTileData

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Читає розширений довідковий запис землі з tiledata.

## Параметри

- `Tile` — graphic/type запису, не serial і не індекс усередині клітинки. Таблицю землі визначає сама назва команди.

## Повернене значення

Array з 7 полів для допустимого graphic. Усі поля int, крім name (string):

- `[0] graphic` - graphic/type запису.
- `[1] flags` — молодші 32 біта прапорів.
- `[2] name` - назва з tiledata (string).
- `[3] texId` - ID текстури землі.
- `[4] wet` — 1 якщо встановлено wet, інакше 0.
- `[5] impassable` - 1 якщо impassable, інакше 0.
- `[6] noDiagonal` — 1 якщо noDiagonal, інакше 0.

Для неприпустимого graphic довідкових властивостей немає: повертається короткий масив `[переданный graphic, 0, ""]`. Перевіряйте повну довжину перед читанням властивостей. Це не Pascal record та не список об'єктів.

## Поведінка

- Команда читає tiledata і не вимагає предмета з цим graphic у світі. Прапори описують ресурс; результат не замінює повноцінну перевірку маршруту.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати ім'я запису — прямий скрипт

**Параметри та порядок виконання:**

- Tile - числовий graphic вибраної таблиці.
- data[2] містить ім'я. Перевірка довжини відокремлює повноцінний запис від короткого запису неприпустимого graphic.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перевірте окремий логічний прапор - функція сценарію

**Параметри та порядок виконання:**

- data[5] — окреме поле impassable: 1 (умова виконана), 0 (умова не виконана).
- Ця перевірка не враховує інші об'єкти у клітині чи здібності персонажа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Вивести graphic та загальну маску прапорів - клас сценарію

**Параметри та порядок виконання:**

- data[0] повторює переданий graphic, data[1] - загальна маска прапорів.
- Маска може одночасно містити кілька бітів; її числове значення не є serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
