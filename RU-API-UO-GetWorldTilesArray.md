[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.

## Параметры

- `minX` — Первая граница X прямоугольника, включённая; 0…65535.
- `minY` — Первая граница Y прямоугольника, включённая; 0…65535.
- `maxX` — Вторая включённая граница X; меньшая/большая из двух X выбираются автоматически.
- `maxY` — Вторая включённая граница Y; меньшая/большая из двух Y выбираются автоматически.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.

## Возвращает

Array записей. Каждый элемент result[i] имеет следующий формат:

Array из 11 полей одной записи; индексы начинаются с 0:

- `[0] kind` — string: "land", "static" либо "object".
- `[1] serial` — int: serial динамического предмета; для land/static равен 0.
- `[2] graphic` — int: type графики.
- `[3] x`, `[4] y` — int: мировые координаты клетки.
- `[5] z` — int: высота основания в мире.
- `[6] hue` — int: цвет, у земли 0.
- `[7] flags` — int: младшие 32 бита флагов tiledata.
- `[8] name` — string: название из tiledata.
- `[9] layer` — int: слой экипировки из tiledata, у земли 0; не индекс статики.
- `[10] height` — int: высота graphic из tiledata, у земли 0; не координата Z.

ArrayLength(result) — число записей, не число клеток и не число шагов маршрута. Результат может быть пустым. У одного x/y может быть несколько записей с разными Z. Запись "object" имеет serial; запись "static" не имеет пригодного serial.

## Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте ArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.
- Статическая часть использует GetStaticTiles: его текущая выборка включает также Multi/Item. Мировой Item может дополнительно присутствовать как "object" с serial; не считайте каждую запись уникальным предметом.
- GetWorldTilesArray ограничивает область 1 000 000 клеток. Превышение или координаты вне 0…65535/map вне 0…255 вызывают ошибку команды, а не частичный массив. Для частого опроса выбирайте небольшую область.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Посчитать и перечислить записи — прямой скрипт

**Параметры и ход выполнения:**

- GetWorldCell читает одну клетку; GetWorldTilesArray в этом примере читает квадрат 3×3 с включёнными границами.
- cells[i] — вложенный массив. tile[0] — категория, [2] — graphic, [5] — Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Показать только записи с serial предмета — функция сценария

**Параметры и ход выполнения:**

- Область выбирается координатами, а не контейнером.
- Проверка kind="object" отделяет серийные предметы от земли/статики; [1] содержит serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Отобрать записи на высоте персонажа — класс сценария

**Параметры и ход выполнения:**

- tile[5] и GetZ() сравниваются в одинаковых единицах мировой высоты.
- Равенство Z фильтрует основание, но не означает проходимость или совпадение этажа целиком.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
