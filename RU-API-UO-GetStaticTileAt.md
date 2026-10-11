[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Возвращает расширенную запись одной записи над землёй выбранной клетки.

## Параметры

- `x` — X клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `y` — Y клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.
- `index` — Порядковый номер записи в результатах GetStaticTiles, начиная с 0. Это не graphic, не Z и не слой экипировки. В форме из 3 аргументов index стоит третьим; в форме из 4 аргументов map третий, index четвёртый.

## Возвращает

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

Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не выбирает чужую запись.

## Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте ArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Раздельно прочитать type, Z и слой — прямой скрипт

**Параметры и ход выполнения:**

- x/y — положение персонажа; карта опущена и выбирается автоматически. Для GetStaticTileAt index=0 означает первую запись.
- Поля [2], [5], [9] имеют разный смысл; все читаются только после проверки длины 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Получить имя и высоту graphic — функция сценария

**Параметры и ход выполнения:**

- Используются те же координаты; GetStaticTileAt читает index=0.
- tile[8] — строка названия, tile[10] — размер по высоте из tiledata, а не Z основания.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Подготовить цель по type и координатам — класс сценария

**Параметры и ход выполнения:**

- WaitTargetTile получает graphic, x, y, z из полей 2…5.
- Это только подготовка следующего target. Пример не запускает применение инструмента или заклинание. serial=0 для статики не следует передавать как ID предмета.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
