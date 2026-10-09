# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає записи над землею в одній клітці карти.

## Точний синтаксис

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Параметри

- `x` — X клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `y` — Y клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна картка. Реальний клієнт читає тайли лише поточної завантаженої картки.

## Повертає

Array - плоска послідовність Integer-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z у `[i*3+1]`, hue у `[i*3+2]`. Порожній масив означає відсутність записів або недоступну картку/клітину. Serial та номер шару тут не повертаються.

## Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.
- У поточному bridge перераховуються Static, Multi та світові Item у ланцюжку клітини. Назва команди не обмежує результат лише записами statics.mul. Порядок ланцюжка не гарантує сортування за Z.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetStaticTiles

Читає записи над землею в одній клітці карти. У цій стадії викликаються `GetStaticTiles`. Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення. Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини. У поточному bridge перераховуються Static, Multi та світові Item у ланцюжку клітини. Назва команди не обмежує результат лише записами statics.mul. Порядок ланцюжка не гарантує сортування за Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetStaticTiles`.

#### 2. GetStaticTiles

Метод `GetStaticTiles` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetStaticTiles`.

Підсумок зовнішньої команди: Array - плоска послідовність Integer-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z у `[i*3+1]`, hue у `[i*3+2]`. Порожній масив означає відсутність записів або недоступну картку/клітину. Serial та номер шару тут не повертаються.


## Приклади

### Порахувати записи клітини

```vb
# Порахувати записи клітини
#
# Читає записи над землею в одній клітці карти.
#
# Array - плоска послідовність Integer-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z у
# `[i*3+1]`, hue у `[i*3+2]`. Порожній масив означає відсутність записів або недоступну
# картку/клітину. Serial та номер шару тут не повертаються.

SUB Main()
    # x/y/map вибирають поточну клітину.
    # Довжина масиву – число полів. Розподіл на 3 дає кількість записів.

    # x/y/map вибирають поточну клітину.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Пояснення параметрів і виконання:**

- x/y/map вибирають поточну клітину.
- Довжина масиву – число полів. Розподіл на 3 дає кількість записів.

### Перебрати graphic та висоту всіх записів

```vb
# Перебрати graphic та висоту всіх записів
#
# Читає записи над землею в одній клітці карти.
#
# Array - плоска послідовність Integer-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z у
# `[i*3+1]`, hue у `[i*3+2]`. Порожній масив означає відсутність записів або недоступну
# картку/клітину. Serial та номер шару тут не повертаються.

SUB Main()
    # offset - індекс першого поля чергової трійки, що збільшується на 3.
    # Перевірка offset+2 захищає читання всього запису.

    # offset - індекс першого поля чергової трійки, що збільшується на 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- offset - індекс першого поля чергової трійки, що збільшується на 3.
- Перевірка offset+2 захищає читання всього запису.

### Прочитати hue першого запису

```vb
# Прочитати hue першого запису
#
# Читає записи над землею в одній клітці карти.
#
# Array - плоска послідовність Integer-трійок `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Число записів дорівнює довжині масиву / 3. Для запису i graphic знаходиться в `[i*3]`, Z у
# `[i*3+1]`, hue у `[i*3+2]`. Порожній масив означає відсутність записів або недоступну
# картку/клітину. Serial та номер шару тут не повертаються.

SUB Main()
    # x+1 вибирає сусідню клітину.
    # tiles[2] - колір першого запису; це третій тайл.

    # x+1 вибирає сусідню клітину.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- x+1 вибирає сусідню клітину.
- tiles[2] - колір першого запису; це третій тайл.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
