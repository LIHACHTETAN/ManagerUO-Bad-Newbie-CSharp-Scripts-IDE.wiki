# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает расширенную запись земли выбранной клетки.

## Точный синтаксис

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Параметры

- `x` — X клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `y` — Y клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.

## Возвращает

Array из 11 полей одной записи; индексы начинаются с 0:

- `[0] kind` — String: "land", "static" либо "object".
- `[1] serial` — Integer: serial динамического предмета; для land/static равен 0.
- `[2] graphic` — Integer: type графики.
- `[3] x`, `[4] y` — Integer: мировые координаты клетки.
- `[5] z` — Integer: высота основания в мире.
- `[6] hue` — Integer: цвет, у земли 0.
- `[7] flags` — Integer: младшие 32 бита флагов tiledata.
- `[8] name` — String: название из tiledata.
- `[9] layer` — Integer: слой экипировки из tiledata, у земли 0; не индекс статики.
- `[10] height` — Integer: высота graphic из tiledata, у земли 0; не координата Z.

Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не выбирает чужую запись.

## Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте GetArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetLandTileAt

Возвращает расширенную запись земли выбранной клетки. Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения. Индексы массивов начинаются с 0. Перед чтением поля проверяйте GetArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetLandTileAt`.

#### 2. GetLandTileAt

Метод `GetLandTileAt` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetLandscapeTile`.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int world = NumberConversions.ToInt(map);
            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();
            return land.Length >= 2
                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetLandTileAt`.

#### 3. GetLandscapeTile

Метод `GetLandscapeTile` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

Итог внешней команды: Array из 11 полей одной записи; индексы начинаются с 0:

- `[0] kind` — String: "land", "static" либо "object".
- `[1] serial` — Integer: serial динамического предмета; для land/static равен 0.
- `[2] graphic` — Integer: type графики.
- `[3] x`, `[4] y` — Integer: мировые координаты клетки.
- `[5] z` — Integer: высота основания в мире.
- `[6] hue` — Integer: цвет, у земли 0.
- `[7] flags` — Integer: младшие 32 бита флагов tiledata.
- `[8] name` — String: название из tiledata.
- `[9] layer` — Integer: слой экипировки из tiledata, у земли 0; не индекс статики.
- `[10] height` — Integer: высота graphic из tiledata, у земли 0; не координата Z.

Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не выбирает чужую запись.


## Примеры

### Раздельно прочитать type, Z и слой

```vb
# Раздельно прочитать type, Z и слой
#
# Возвращает расширенную запись земли выбранной клетки.
#
# Array из 11 полей одной записи; индексы начинаются с 0:
#
# - `[0] kind` — String: "land", "static" либо "object".
# - `[1] serial` — Integer: serial динамического предмета; для land/static равен 0.
# - `[2] graphic` — Integer: type графики.
# - `[3] x`, `[4] y` — Integer: мировые координаты клетки.
# - `[5] z` — Integer: высота основания в мире.
# - `[6] hue` — Integer: цвет, у земли 0.
# - `[7] flags` — Integer: младшие 32 бита флагов tiledata.
# - `[8] name` — String: название из tiledata.
# - `[9] layer` — Integer: слой экипировки из tiledata, у земли 0; не индекс статики.
# - `[10] height` — Integer: высота graphic из tiledata, у земли 0; не координата Z.
#
# Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для
# GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не
# выбирает чужую запись.

SUB Main()
    # x/y — положение персонажа; карта опущена и выбирается автоматически. Для GetStaticTileAt
    # index=0 означает первую запись.
    # Поля [2], [5], [9] имеют разный смысл; все читаются только после проверки длины 11.

    # x/y — положение персонажа; карта опущена и выбирается автоматически. Для GetStaticTileAt index=0 означает первую запись.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- x/y — положение персонажа; карта опущена и выбирается автоматически. Для GetStaticTileAt index=0 означает первую запись.
- Поля [2], [5], [9] имеют разный смысл; все читаются только после проверки длины 11.

### Получить имя и высоту graphic

```vb
# Получить имя и высоту graphic
#
# Возвращает расширенную запись земли выбранной клетки.
#
# Array из 11 полей одной записи; индексы начинаются с 0:
#
# - `[0] kind` — String: "land", "static" либо "object".
# - `[1] serial` — Integer: serial динамического предмета; для land/static равен 0.
# - `[2] graphic` — Integer: type графики.
# - `[3] x`, `[4] y` — Integer: мировые координаты клетки.
# - `[5] z` — Integer: высота основания в мире.
# - `[6] hue` — Integer: цвет, у земли 0.
# - `[7] flags` — Integer: младшие 32 бита флагов tiledata.
# - `[8] name` — String: название из tiledata.
# - `[9] layer` — Integer: слой экипировки из tiledata, у земли 0; не индекс статики.
# - `[10] height` — Integer: высота graphic из tiledata, у земли 0; не координата Z.
#
# Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для
# GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не
# выбирает чужую запись.

SUB Main()
    # Используются те же координаты; GetStaticTileAt читает index=0.
    # tile[8] — строка названия, tile[10] — размер по высоте из tiledata, а не Z основания.

    # Используются те же координаты; GetStaticTileAt читает index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Используются те же координаты; GetStaticTileAt читает index=0.
- tile[8] — строка названия, tile[10] — размер по высоте из tiledata, а не Z основания.

### Подготовить цель по type и координатам

```vb
# Подготовить цель по type и координатам
#
# Возвращает расширенную запись земли выбранной клетки.
#
# Array из 11 полей одной записи; индексы начинаются с 0:
#
# - `[0] kind` — String: "land", "static" либо "object".
# - `[1] serial` — Integer: serial динамического предмета; для land/static равен 0.
# - `[2] graphic` — Integer: type графики.
# - `[3] x`, `[4] y` — Integer: мировые координаты клетки.
# - `[5] z` — Integer: высота основания в мире.
# - `[6] hue` — Integer: цвет, у земли 0.
# - `[7] flags` — Integer: младшие 32 бита флагов tiledata.
# - `[8] name` — String: название из tiledata.
# - `[9] layer` — Integer: слой экипировки из tiledata, у земли 0; не индекс статики.
# - `[10] height` — Integer: высота graphic из tiledata, у земли 0; не координата Z.
#
# Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для
# GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не
# выбирает чужую запись.

SUB Main()
    # WaitTargetTile получает graphic, x, y, z из полей 2…5.
    # Это только подготовка следующего target. Пример не запускает применение инструмента или
    # заклинание. serial=0 для статики не следует передавать как ID предмета.

    # WaitTargetTile получает graphic, x, y, z из полей 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- WaitTargetTile получает graphic, x, y, z из полей 2…5.
- Это только подготовка следующего target. Пример не запускает применение инструмента или заклинание. serial=0 для статики не следует передавать как ID предмета.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
