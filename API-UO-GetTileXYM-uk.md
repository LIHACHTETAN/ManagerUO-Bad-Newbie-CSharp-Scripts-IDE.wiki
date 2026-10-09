# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.

## Точний синтаксис

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Параметри

- `x` — Координата клітин X, Integer.
- `y` — Координата клітин Y, Integer.
- `map` — номер картки; повинен збігатися з World.MapIndex і World.Map повинен існувати.
- `tileStart` — Нижній включений кордон Graphic.
- `tileEnd` — Верхня включена межа Graphic. Зворотний діапазон не переставляється та не дає збігів.
- `uoPath` — Параметр сумісності перетворюється на String, але поточний bridge його не використовує та не завантажує іншу папку файлів UO.

## Повертає

Array Integer з плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає порожній масив та повідомлення; відсутність збігів також дає порожній масив.

## Поведінка

- Іде по World.Map.GetTile(x,y).TNext і перевіряє tileStart<=Graphic<=tileEnd. Типи об'єктів окремо не фільтруються: це ланцюг клітини, а не тільки statics.
- Команда читає завантажену клієнтську геометрію. Дані з іншого map/facet не завантажуються. Параметр uoPath не використовується для завантаження файлів; число записів дорівнює довжині масиву/4.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetTileXYM

Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти. У цій стадії викликаються `GetTileXYM`. Іде по World.Map.GetTile(x,y).TNext і перевіряє tileStart<=Graphic<=tileEnd. Типи об'єктів окремо не фільтруються: це ланцюг клітини, а не тільки statics. Команда читає завантажену клієнтську геометрію. Дані з іншого map/facet не завантажуються. Параметр uoPath не використовується для завантаження файлів; число записів дорівнює довжині масиву/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetTileXYM`.

#### 2. GetTileXYM

Метод `GetTileXYM` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTileXYM`.

Підсумок зовнішньої команди: Array Integer з плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає порожній масив та повідомлення; відсутність збігів також дає порожній масив.


## Приклади

### Усі графіки поточної клітини

```vb
# Усі графіки поточної клітини
#
# Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.
#
# Array Integer з плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає
# порожній масив та повідомлення; відсутність збігів також дає порожній масив.

SUB Main()
    # Кожен запис займає чотири Integer.

    # Кожен запис займає чотири Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Пояснення параметрів і виконання:**

- Кожен запис займає чотири Integer.

### Друкувати graphic та висоту

```vb
# Друкувати graphic та висоту
#
# Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.
#
# Array Integer з плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає
# порожній масив та повідомлення; відсутність збігів також дає порожній масив.

SUB Main()
    # Індекси i та i+3 відповідають graphic та z одного запису.

    # Індекси i та i+3 відповідають graphic та z одного запису.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Індекси i та i+3 відповідають graphic та z одного запису.

### Зворотній діапазон

```vb
# Зворотній діапазон
#
# Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.
#
# Array Integer з плоскими четвірками [graphic,x,y,z,graphic,x,y,z,...]. Помилка картки дає
# порожній масив та повідомлення; відсутність збігів також дає порожній масив.

SUB Main()
    # Діапазон 100..99 не містить жодного graphic і дає порожній масив.

    # Діапазон 100..99 не містить жодного graphic і дає порожній масив.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Пояснення параметрів і виконання:**

- Діапазон 100..99 не містить жодного graphic і дає порожній масив.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
