# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає розширений запис одного запису над землею вибраної клітини.

## Точний синтаксис

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## Параметри

- `x` — X клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `y` — Y клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна картка. Реальний клієнт читає тайли лише поточної завантаженої картки.
- `index` — Порядковий номер запису у результатах GetStaticTiles, починаючи з 0. Це не graphic, не Z та не шар екіпірування. У формі 3 аргументів index стоїть третім; у формі 4 аргументів map третій, index четвертий.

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

#### 1. GetStaticTileAt

Повертає розширений запис одного запису над землею вибраної клітини. Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення. Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetStaticTileAt`.

#### 2. GetStaticTileAt

Метод `GetStaticTileAt` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetStaticTiles`.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetStaticTileAt`.

#### 3. GetStaticTiles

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
# Повертає розширений запис одного запису над землею вибраної клітини.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Повертає розширений запис одного запису над землею вибраної клітини.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Повертає розширений запис одного запису над землею вибраної клітини.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- WaitTargetTile отримує graphic, x, y, z з полів 2…5.
- Це лише підготовка наступного target. Приклад не запускає застосування інструменту або заклинання. serial=0 для статики не слід передавати як предмет ID.

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
