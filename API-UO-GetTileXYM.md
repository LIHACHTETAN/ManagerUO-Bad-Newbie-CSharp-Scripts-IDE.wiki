[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.

## Параметри

- `x` — комірки координат X, int.
- `y` — комірки координат Y, int.
- `map` - Номер карти; повинен збігатися з World.MapIndex, і World.Map має існувати.
- `tileStart` — Нижній включений кордон Graphic.
- `tileEnd` - Верхня включена межа Graphic. Зворотний діапазон не переставляється та не дає збігів.
- `uoPath` — Параметр сумісності перетворюється на string, але поточний bridge його не використовує та не завантажує іншу папку файлів UO.

## Повернене значення

Array int із плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає порожній масив та повідомлення; відсутність збігів також дає порожній масив.

## Поведінка

- Іде по World.Map.GetTile(x,y).TNext і перевіряє tileStart<=Graphic<=tileEnd. Типи об'єктів окремо не фільтруються: це ланцюжок клітини, а не лише statics.
- Команда читає завантажену клієнтську геометрію. Дані з іншого map/facet не завантажуються. Параметр uoPath не використовується для завантаження файлів; число записів дорівнює довжині масиву/4.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Усі графіки поточної клітини – прямий скрипт.

**Параметри та порядок виконання:**

- Кожен запис займає чотири int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Друкувати graphic та висоту — функція сценарію

**Параметри та порядок виконання:**

- Індекси i та i+3 відповідають graphic та z одного запису.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Зворотній діапазон – клас сценарію

**Параметри та порядок виконання:**

- Діапазон 100..99 не містить жодного graphic і дає порожній масив.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
