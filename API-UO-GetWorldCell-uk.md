# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.

## Точний синтаксис

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## Параметри

- `x` — X клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
- `y` — Y клітини поточної завантаженої картки; світова координата, не позиція всередині гампа.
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

#### 1. GetWorldCell

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.

Зареєстровані форми:
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

Дані належать до поточної завантаженої картки. Інша карта чи недоступна клітина дають порожній масив. Прямі запити тайлів можуть додатково повідомляти про розбіжність картки; GetWorldCell та GetWorldTilesArray відразу повертають порожній масив без такого повідомлення.

Перевірений фрагмент C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetWorldCell`.

#### 2. GetWorldCell

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Індекси масивів починаються із 0. Перед читанням поля перевіряйте GetArrayLength. Z означає висоту у світі; layer — властивість екіпірування із tiledata, а index — порядковий номер запису клітини.

Перевірений фрагмент C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetWorldCell`.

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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
