# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає розширений запис землі обраної клітини.

## Точний синтаксис

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Параметри

- `x` — X клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `y` — Y клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна картка. Реальний клієнт читає тайли лише поточної завантаженої картки.

## Повертає

Array із 11 полів одного запису; індекси починаються з 0:

- `[0] kind` - String: "land", "static" або "object".
- `[1] serial` - Integer: serial динамічного предмета; для land/static дорівнює 0.
- `[2] graphic` - Integer: type графіки.
- `[3] x`, `[4] y` - Integer: світові координати клітини.
- `[5] z` - Integer: висота основи у світі.
- `[6] hue` - Integer: колір, біля землі 0.
- `[7] flags` - Integer: молодші 32 бита прапорів tiledata.
- `[8] name` - String: назва з tiledata.
- `[9] layer` - Integer: шар екіпірування з tiledata, біля землі 0; не індекс статики.
- `[10] height` - Integer: висота graphic з tiledata, біля землі 0; не координати Z.

Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для GetStaticTileAt негативний/надто великий index також дає `[]`; переповнення індексу не вибирає чужий запис.

## Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetLandTileAt

Повертає розширений запис землі обраної клітини. Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення. Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetLandTileAt`.

#### 2. GetLandTileAt

Метод `GetLandTileAt` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetLandscapeTile`.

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

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetLandTileAt`.

#### 3. GetLandscapeTile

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

Підсумок зовнішньої команди: Array із 11 полів одного запису; індекси починаються з 0:

- `[0] kind` - String: "land", "static" або "object".
- `[1] serial` - Integer: serial динамічного предмета; для land/static дорівнює 0.
- `[2] graphic` - Integer: type графіки.
- `[3] x`, `[4] y` - Integer: світові координати клітини.
- `[5] z` - Integer: висота основи у світі.
- `[6] hue` - Integer: колір, біля землі 0.
- `[7] flags` - Integer: молодші 32 бита прапорів tiledata.
- `[8] name` - String: назва з tiledata.
- `[9] layer` - Integer: шар екіпірування з tiledata, біля землі 0; не індекс статики.
- `[10] height` - Integer: висота graphic з tiledata, біля землі 0; не координати Z.

Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для GetStaticTileAt негативний/надто великий index також дає `[]`; переповнення індексу не вибирає чужий запис.


## Приклади

### Окремо прочитати type, Z та шар

```vb
# Окремо прочитати type, Z та шар
#
# Повертає розширений запис землі обраної клітини.
#
# Array із 11 полів одного запису; індекси починаються з 0:
#
# - `[0] kind` - String: "land", "static" або "object".
# - `[1] serial` - Integer: serial динамічного предмета; для land/static дорівнює 0.
# - `[2] graphic` - Integer: type графіки.
# - `[3] x`, `[4] y` - Integer: світові координати клітини.
# - `[5] z` - Integer: висота основи у світі.
# - `[6] hue` - Integer: колір, біля землі 0.
# - `[7] flags` - Integer: молодші 32 бита прапорів tiledata.
# - `[8] name` - String: назва з tiledata.
# - `[9] layer` - Integer: шар екіпірування з tiledata, біля землі 0; не індекс статики.
# - `[10] height` - Integer: висота graphic з tiledata, біля землі 0; не координати Z.
#
# Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для
# GetStaticTileAt негативний/надто великий index також дає `[]`; переповнення індексу не вибирає
# чужий запис.

SUB Main()
    # x/y - положення персонажа; карта опущена та вибирається автоматично. Для GetStaticTileAt
    # index=0 означає перший запис.
    # Поля [2], [5], [9] мають різний зміст; усі читаються лише після перевірки довжини 11.

    # x/y - положення персонажа; карта опущена та вибирається автоматично. Для GetStaticTileAt index=0 означає перший запис.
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

**Пояснення параметрів і виконання:**

- x/y - положення персонажа; карта опущена та вибирається автоматично. Для GetStaticTileAt index=0 означає перший запис.
- Поля [2], [5], [9] мають різний зміст; усі читаються лише після перевірки довжини 11.

### Отримати ім'я та висоту graphic

```vb
# Отримати ім'я та висоту graphic
#
# Повертає розширений запис землі обраної клітини.
#
# Array із 11 полів одного запису; індекси починаються з 0:
#
# - `[0] kind` - String: "land", "static" або "object".
# - `[1] serial` - Integer: serial динамічного предмета; для land/static дорівнює 0.
# - `[2] graphic` - Integer: type графіки.
# - `[3] x`, `[4] y` - Integer: світові координати клітини.
# - `[5] z` - Integer: висота основи у світі.
# - `[6] hue` - Integer: колір, біля землі 0.
# - `[7] flags` - Integer: молодші 32 бита прапорів tiledata.
# - `[8] name` - String: назва з tiledata.
# - `[9] layer` - Integer: шар екіпірування з tiledata, біля землі 0; не індекс статики.
# - `[10] height` - Integer: висота graphic з tiledata, біля землі 0; не координати Z.
#
# Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для
# GetStaticTileAt негативний/надто великий index також дає `[]`; переповнення індексу не вибирає
# чужий запис.

SUB Main()
    # Використовуються самі координати; GetStaticTileAt читає index=0.
    # tile[8] — рядок назви, tile[10] — розмір за висотою із tiledata, а не Z основи.

    # Використовуються самі координати; GetStaticTileAt читає index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Використовуються самі координати; GetStaticTileAt читає index=0.
- tile[8] — рядок назви, tile[10] — розмір за висотою із tiledata, а не Z основи.

### Підготувати мету по type та координатам

```vb
# Підготувати мету по type та координатам
#
# Повертає розширений запис землі обраної клітини.
#
# Array із 11 полів одного запису; індекси починаються з 0:
#
# - `[0] kind` - String: "land", "static" або "object".
# - `[1] serial` - Integer: serial динамічного предмета; для land/static дорівнює 0.
# - `[2] graphic` - Integer: type графіки.
# - `[3] x`, `[4] y` - Integer: світові координати клітини.
# - `[5] z` - Integer: висота основи у світі.
# - `[6] hue` - Integer: колір, біля землі 0.
# - `[7] flags` - Integer: молодші 32 бита прапорів tiledata.
# - `[8] name` - String: назва з tiledata.
# - `[9] layer` - Integer: шар екіпірування з tiledata, біля землі 0; не індекс статики.
# - `[10] height` - Integer: висота graphic з tiledata, біля землі 0; не координати Z.
#
# Порожній масив `[]` означає відсутність запису або недоступну картку/клітину. Для
# GetStaticTileAt негативний/надто великий index також дає `[]`; переповнення індексу не вибирає
# чужий запис.

SUB Main()
    # WaitTargetTile отримує graphic, x, y, z з полів 2…5.
    # Це лише підготовка наступного target. Приклад не запускає застосування інструменту або
    # заклинання. serial=0 для статики не слід передавати як предмет ID.

    # WaitTargetTile отримує graphic, x, y, z з полів 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- WaitTargetTile отримує graphic, x, y, z з полів 2…5.
- Це лише підготовка наступного target. Приклад не запускає застосування інструменту або заклинання. serial=0 для статики не слід передавати як предмет ID.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
