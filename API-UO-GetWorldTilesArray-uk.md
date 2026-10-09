# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.

## Точний синтаксис

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Параметри

- `minX` — Перша межа X прямокутника включена; 0…65535.
- `minY` — Перша межа Y прямокутника включена; 0…65535.
- `maxX` — Друга включена межа X; менша/велика із двох X вибираються автоматично.
- `maxY` — Друга включена межа Y; менша/велика із двох Y вибираються автоматично.
- `map` — Номер картки. Якщо цей аргумент відсутній у вибраній формі, використовується поточна картка. Реальний клієнт читає тайли лише поточної завантаженої картки.

## Повертає

Array записів. Кожен елемент result[i] має такий формат:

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

GetArrayLength(result) — число записів, не число клітин і кількість кроків маршруту. Результат може бути пустим. Один x/y може мати кілька записів з різними Z. Запис "object" має serial; запис "static" не має відповідного serial.

## Поведінка

- Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.
- Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.
- Статична частина використовує GetStaticTiles: його поточна вибірка також включає Multi/Item. Світовий Item може додатково бути присутнім як "object" з serial; не рахуйте кожен запис унікальним предметом.
- GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. GetWorldTilesArray

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.

Зареєстровані форми:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.

Перевірений фрагмент C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetWorldTilesArray`.

#### 2. GetWorldItems

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

Перевірений фрагмент C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWorldItems`.

#### 3. GetX

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Статична частина використовує GetStaticTiles: його поточна вибірка також включає Multi/Item. Світовий Item може додатково бути присутнім як "object" з serial; не рахуйте кожен запис унікальним предметом.

Перевірений фрагмент C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetX`.

#### 4. GetY

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

Перевірений фрагмент C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetY`.

#### 5. GetGraphics

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

Перевірений фрагмент C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGraphics`.

#### 6. GetZ

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

Перевірений фрагмент C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetZ`.

#### 7. GetColor

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

GetWorldTilesArray обмежує область 1 000 000 клітин. Перевищення або координати поза 0…65535/map поза 0…255 викликають помилку команди, а не частковий масив. Для найчастішого опитування вибирайте невелику область.

Перевірений фрагмент C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetColor`.

Array записів. Кожен елемент result[i] має такий формат:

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

GetArrayLength(result) — число записів, не число клітин і кількість кроків маршруту. Результат може бути пустим. Один x/y може мати кілька записів з різними Z. Запис "object" має serial; запис "static" не має відповідного serial.


## Приклади

### Порахувати та перерахувати записи

```vb
# Порахувати та перерахувати записи
#
# Читає розширені записи землі, записів над землею та завантажених світових предметів у
# вибраної області.
#
# Array записів. Кожен елемент result[i] має такий формат:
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
# GetArrayLength(result) — число записів, не число клітин і кількість кроків маршруту. Результат
# може бути порожнім. Один x/y може мати кілька записів з різними Z. Запис "object"
# має serial; запис "static" не має відповідного serial.

SUB Main()
    # GetWorldCell читає одну клітину; GetWorldTilesArray у цьому прикладі читає квадрат 3×3 з
    # включеними межами.
    # cells[i] - вкладений масив. tile[0] - категорія, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- GetWorldCell читає одну клітину; GetWorldTilesArray у цьому прикладі читає квадрат 3×3 із включеними межами.
- cells[i] - вкладений масив. tile[0] - категорія, [2] - graphic, [5] - Z.

### Показати тільки записи з serial предмета

```vb
# Показати тільки записи з serial предмета
#
# Читає розширені записи землі, записів над землею та завантажених світових предметів у
# вибраної області.
#
# Array записів. Кожен елемент result[i] має такий формат:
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
# GetArrayLength(result) — число записів, не число клітин і кількість кроків маршруту. Результат
# може бути порожнім. Один x/y може мати кілька записів з різними Z. Запис "object"
# має serial; запис "static" не має відповідного serial.

SUB Main()
    # Область вибирається координатами, а чи не контейнером.
    # Перевірка kind="object" відокремлює серійні предмети від землі/статики; [1] містить serial.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- Область вибирається координатами, а чи не контейнером.
- Перевірка kind="object" відокремлює серійні предмети від землі/статики; [1] містить serial.

### Відібрати записи на висоті персонажа

```vb
# Відібрати записи на висоті персонажа
#
# Читає розширені записи землі, записів над землею та завантажених світових предметів у
# вибраної області.
#
# Array записів. Кожен елемент result[i] має такий формат:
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
# GetArrayLength(result) — число записів, не число клітин і кількість кроків маршруту. Результат
# може бути порожнім. Один x/y може мати кілька записів з різними Z. Запис "object"
# має serial; запис "static" не має відповідного serial.

SUB Main()
    # tile[5] та GetZ() порівнюються в однакових одиницях світової висоти.
    # Рівність Z фільтрує основу, але не означає прохідність або збіг поверху цілком.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- tile[5] та GetZ() порівнюються в однакових одиницях світової висоти.
- Рівність Z фільтрує основу, але не означає прохідність або збіг поверху цілком.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
