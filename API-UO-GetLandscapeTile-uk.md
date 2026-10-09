# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає землю однієї клітки поточної картки.

## Точний синтаксис

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Параметри

- `x` — X клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `y` — Y клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна картка. Реальний клієнт читає тайли лише поточної завантаженої картки.

## Повертає

Array з трьох Integer: `[0] graphic` - type землі; `[1] z` - світова висота землі; `[2] flags` - молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі, повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.

## Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetLandscapeTile

Читає землю однієї клітки поточної картки. У цій стадії викликаються `GetLandscapeTile`. Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення. Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetLandscapeTile`.

#### 2. GetLandscapeTile

Метод `GetLandscapeTile` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLandscapeTile`.

Підсумок зовнішньої команди: Array із трьох Integer: `[0] graphic` - type землі; `[1] z` - світова висота землі; `[2] flags` - молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі, повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.


## Приклади

### Показати землю під персонажем

```vb
# Показати землю під персонажем
#
# Читає землю однієї клітки поточної картки.
#
# Array з трьох Integer: `[0] graphic` - type землі; `[1] z` - світова висота землі; `[2] flags`
# - молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі,
# повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.

SUB Main()
    # x/y беруться з позиції персонажа; map=WorldNum() вибирає поточну картку.
    # Наявність трьох полів перевіряється до індексації; land[0] - graphic, land[1] - Z.

    # x/y беруться з позиції персонажа; map=WorldNum() вибирає поточну картку.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- x/y беруться з позиції персонажа; map=WorldNum() вибирає поточну картку.
- Наявність трьох полів перевіряється до індексації; land[0] - graphic, land[1] - Z.

### Порівняти висоту сусідньої клітини

```vb
# Порівняти висоту сусідньої клітини
#
# Читає землю однієї клітки поточної картки.
#
# Array з трьох Integer: `[0] graphic` - type землі; `[1] z` - світова висота землі; `[2] flags`
# - молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі,
# повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.

SUB Main()
    # x+1 - сусідня клітина, y і map зберігаються.
    # deltaZ порівнює землю та персонажа. Це не перевірка прохідності: мости та статики враховуються
    # окремо.

    # x+1 - сусідня клітина, y і map зберігаються.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- x+1 - сусідня клітина, y і map зберігаються.
- deltaZ порівнює землю та персонажа. Це не перевірка прохідності: мости та статики враховуються окремо.

### Прочитати назву знайденої землі

```vb
# Прочитати назву знайденої землі
#
# Читає землю однієї клітки поточної картки.
#
# Array з трьох Integer: `[0] graphic` - type землі; `[1] z` - світова висота землі; `[2] flags`
# - молодші 32 біта tiledata-прапорів. Якщо карта/клітина недоступна або немає землі,
# повертається порожній масив `[]`. Це плоский запис, а не список із трьох тайлів.

SUB Main()
    # group=0 вибирає землю; land[0] - graphic.
    # GetTileName повертає текст, тоді як GetLandscapeTile повертає масив.

    # group=0 вибирає землю; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- group=0 вибирає землю; land[0] - graphic.
- GetTileName повертає текст, тоді як GetLandscapeTile повертає масив.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
