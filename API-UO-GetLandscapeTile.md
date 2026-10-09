# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает землю одной клетки текущей карты.

## Точный синтаксис

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Параметры

- `x` — X клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `y` — Y клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.

## Возвращает

Array из трёх Integer: `[0] graphic` — type земли; `[1] z` — мировая высота земли; `[2] flags` — младшие 32 бита tiledata-флагов. Если карта/клетка недоступна или земли нет, возвращается пустой массив `[]`. Это плоская запись, а не список из трёх тайлов.

## Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте GetArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetLandscapeTile

Читает землю одной клетки текущей карты. В этой стадии вызываются `GetLandscapeTile`. Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения. Индексы массивов начинаются с 0. Перед чтением поля проверяйте GetArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetLandscapeTile`.

#### 2. GetLandscapeTile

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

Итог внешней команды: Array из трёх Integer: `[0] graphic` — type земли; `[1] z` — мировая высота земли; `[2] flags` — младшие 32 бита tiledata-флагов. Если карта/клетка недоступна или земли нет, возвращается пустой массив `[]`. Это плоская запись, а не список из трёх тайлов.


## Примеры

### Показать землю под персонажем

```vb
# Показать землю под персонажем
#
# Читает землю одной клетки текущей карты.
#
# Array из трёх Integer: `[0] graphic` — type земли; `[1] z` — мировая высота земли; `[2] flags`
# — младшие 32 бита tiledata-флагов. Если карта/клетка недоступна или земли нет, возвращается
# пустой массив `[]`. Это плоская запись, а не список из трёх тайлов.

SUB Main()
    # x/y берутся из позиции персонажа; map=WorldNum() выбирает текущую карту.
    # Наличие трёх полей проверяется до индексации; land[0] — graphic, land[1] — Z.

    # x/y берутся из позиции персонажа; map=WorldNum() выбирает текущую карту.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- x/y берутся из позиции персонажа; map=WorldNum() выбирает текущую карту.
- Наличие трёх полей проверяется до индексации; land[0] — graphic, land[1] — Z.

### Сравнить высоту соседней клетки

```vb
# Сравнить высоту соседней клетки
#
# Читает землю одной клетки текущей карты.
#
# Array из трёх Integer: `[0] graphic` — type земли; `[1] z` — мировая высота земли; `[2] flags`
# — младшие 32 бита tiledata-флагов. Если карта/клетка недоступна или земли нет, возвращается
# пустой массив `[]`. Это плоская запись, а не список из трёх тайлов.

SUB Main()
    # x+1 — соседняя клетка, y и map сохраняются.
    # deltaZ сравнивает землю и персонажа. Это не проверка проходимости: мосты и статики учитываются
    # отдельно.

    # x+1 — соседняя клетка, y и map сохраняются.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- x+1 — соседняя клетка, y и map сохраняются.
- deltaZ сравнивает землю и персонажа. Это не проверка проходимости: мосты и статики учитываются отдельно.

### Прочитать название найденной земли

```vb
# Прочитать название найденной земли
#
# Читает землю одной клетки текущей карты.
#
# Array из трёх Integer: `[0] graphic` — type земли; `[1] z` — мировая высота земли; `[2] flags`
# — младшие 32 бита tiledata-флагов. Если карта/клетка недоступна или земли нет, возвращается
# пустой массив `[]`. Это плоская запись, а не список из трёх тайлов.

SUB Main()
    # group=0 выбирает землю; land[0] — graphic.
    # GetTileName возвращает текст, тогда как GetLandscapeTile возвращает массив.

    # group=0 выбирает землю; land[0] — graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- group=0 выбирает землю; land[0] — graphic.
- GetTileName возвращает текст, тогда как GetLandscapeTile возвращает массив.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
