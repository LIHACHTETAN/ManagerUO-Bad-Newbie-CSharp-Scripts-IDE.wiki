# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.

## Точный синтаксис

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Параметры

- `x` — Координата X клетки, Integer.
- `y` — Координата Y клетки, Integer.
- `map` — Номер карты; должен совпадать с World.MapIndex, и World.Map должен существовать.
- `tileStart` — Нижняя включённая граница Graphic.
- `tileEnd` — Верхняя включённая граница Graphic. Обратный диапазон не переставляется и не даёт совпадений.
- `uoPath` — Параметр совместимости преобразуется в String, но текущий bridge его не использует и не загружает другую папку файлов UO.

## Возвращает

Array Integer с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.

## Поведение

- Идёт по World.Map.GetTile(x,y).TNext и проверяет tileStart<=Graphic<=tileEnd. Типы объектов отдельно не фильтруются: это цепочка клетки, а не только statics.
- Команда читает клиентскую загруженную геометрию. Данные с другого map/facet не загружаются. Параметр uoPath не используется для загрузки файлов; число записей равно длине массива/4.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetTileXYM

Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты. В этой стадии вызываются `GetTileXYM`. Идёт по World.Map.GetTile(x,y).TNext и проверяет tileStart<=Graphic<=tileEnd. Типы объектов отдельно не фильтруются: это цепочка клетки, а не только statics. Команда читает клиентскую загруженную геометрию. Данные с другого map/facet не загружаются. Параметр uoPath не используется для загрузки файлов; число записей равно длине массива/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetTileXYM`.

#### 2. GetTileXYM

Метод `GetTileXYM` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetTileXYM`.

Итог внешней команды: Array Integer с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.


## Примеры

### Все графики текущей клетки

```vb
# Все графики текущей клетки
#
# Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.
#
# Array Integer с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт
# пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.

SUB Main()
    # Каждая запись занимает четыре Integer.

    # Каждая запись занимает четыре Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Разбор параметров и выполнения:**

- Каждая запись занимает четыре Integer.

### Печатать graphic и высоту

```vb
# Печатать graphic и высоту
#
# Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.
#
# Array Integer с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт
# пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.

SUB Main()
    # Индексы i и i+3 соответствуют graphic и z одной записи.

    # Индексы i и i+3 соответствуют graphic и z одной записи.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Индексы i и i+3 соответствуют graphic и z одной записи.

### Обратный диапазон

```vb
# Обратный диапазон
#
# Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.
#
# Array Integer с плоскими четвёрками [graphic,x,y,z,graphic,x,y,z,...]. Ошибка карты даёт
# пустой массив и сообщение; отсутствие совпадений также даёт пустой массив.

SUB Main()
    # Диапазон 100..99 не содержит ни одного graphic и даёт пустой массив.

    # Диапазон 100..99 не содержит ни одного graphic и даёт пустой массив.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Разбор параметров и выполнения:**

- Диапазон 100..99 не содержит ни одного graphic и даёт пустой массив.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
