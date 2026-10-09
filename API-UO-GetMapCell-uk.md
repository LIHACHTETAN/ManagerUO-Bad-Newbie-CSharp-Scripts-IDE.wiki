# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає graphic, висоту та прапори землі в одній клітці карти.

## Точний синтаксис

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Параметри

- `X` — Світова координата X клітини поточної карти, не становище в гампі.
- `Y` — Світова координата Y клітини поточної картки.
- `WorldNum` — Номер картки/фасету; Використовуйте UO.WorldNum(). Читається лише поточна завантажена картка.

## Повертає

Array з трьох Integer: [0] graphic/type землі, [1] світова Z підстави land, [2] молодші 32 бита прапорів tiledata. Недоступна клітина чи інша карта дають порожній Array. Це не serial, Boolean або Pascal record; не використовуйте поля.Tile/.Z. Для кількості полів викликайте GetArrayLength(cell).

## Поведінка

- Команда читає локальну картку та не запускає рух або target. Клітина поза розмірами карти не підміняється клітиною сусіднього стовпця.
- Висота Z, graphic/type, колір hue, прапори та шар екіпірування мають різний зміст. Нульовий graphic або Z=0 можуть бути допустимими даними; перевіряйте форму результату.

### Внутрішні функції: від дзвінка до результату

Це ланцюжок справжніх C#-методів клієнта. Імена внутрішніх методів не є додатковими командами UO. Код, що запускається, і всі допоміжні процедури наведені нижче.

#### 1. ExecuteClientApiCompatibility

Гілка GetMapCell приймає три аргументи X/Y/WorldNum і перетворює їх на Integer.

Копіює int[] із bridge.GetLandscapeTile до Array значень скрипту, зберігаючи порядок всіх трьох полів.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Отримує карту X/Y/карту через Invoke на ігровому потоці. При розбіжності картки повертає порожній int[]; інакше шукає Land у списку клітини.

Повертає [graphic, Z, flags32] чи порожній масив. Z - основа land, flags32 - молодші 32 біта tiledata. GetSurfaceZ читає окремо AverageZ.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Отримує X/Y блок карти та прапор load. Перевіряє обидві осі до обчислення лінійного індексу; негативні та занадто великі координати дають null.

Повертає завантажений/перевикористовується Chunk або null. При load=true може прочитати блок із ресурсів; холодне читання не має жорсткої гарантії часу.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Читання не переміщає персонажа та не відправляє команди серверу. Геометрія змінюється між запитами; отриманий масив – результат цього читання, а не передплата змін.


## Приклади

### Прочитати землю під персонажем

```vb
# Прочитати землю під персонажем
#
# Читає graphic, висоту та прапори землі в одній клітці карти.
#
# Array з трьох Integer: [0] graphic/type землі, [1] світова Z підстави land, [2] молодші 32
# бита прапорів tiledata. Недоступна клітина чи інша карта дають порожній Array. Це не serial,
# Boolean або Pascal record; не використовуйте поля.Tile/.Z. Для кількості полів викликайте
# GetArrayLength(cell).

SUB Main()
    # X/Y беруться у self, WorldNum - поточна карта. cell зберігає всі поля одного дзвінка.
    # Індекси починаються з 0. cell[1] - висота, а не ознака успішного пошуку; порожній масив
    # перевіряється до індексації.

    # X/Y беруться у self, WorldNum - поточна карта. cell зберігає всі поля одного дзвінка.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- X/Y беруться у self, WorldNum - поточна карта. cell зберігає всі поля одного дзвінка.
- Індекси починаються з 0. cell[1] - висота, а не ознака успішного пошуку; порожній масив перевіряється до індексації.

### Порівняти дві сусідні клітини

```vb
# Порівняти дві сусідні клітини
#
# Читає graphic, висоту та прапори землі в одній клітці карти.
#
# Array з трьох Integer: [0] graphic/type землі, [1] світова Z підстави land, [2] молодші 32
# бита прапорів tiledata. Недоступна клітина чи інша карта дають порожній Array. Це не serial,
# Boolean або Pascal record; не використовуйте поля.Tile/.Z. Для кількості полів викликайте
# GetArrayLength(cell).

SUB Main()
    # Другий виклик читає клітинку на схід, обидва використовують одну картку.
    # Різниця висот землі не доводить прохідність: стіни, статики та інші об'єкти перевіряються
    # окремо.

    # Другий виклик читає клітинку на схід, обидва використовують одну картку.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Другий виклик читає клітинку на схід, обидва використовують одну картку.
- Різниця висот землі не доводить прохідність: стіни, статики та інші об'єкти перевіряються окремо.

### Порівняти основу землі із середньою поверхнею

```vb
# Порівняти основу землі із середньою поверхнею
#
# Читає graphic, висоту та прапори землі в одній клітці карти.
#
# Array з трьох Integer: [0] graphic/type землі, [1] світова Z підстави land, [2] молодші 32
# бита прапорів tiledata. Недоступна клітина чи інша карта дають порожній Array. Це не serial,
# Boolean або Pascal record; не використовуйте поля.Tile/.Z. Для кількості полів викликайте
# GetArrayLength(cell).

SUB Main()
    # GetMapCell читає Land.Z; GetSurfaceZ читає Land.AverageZ.
    # Обидва значення є заввишки. На похилій землі можуть відрізнятися; це не висота статі будинку.

    # GetMapCell читає Land.Z; GetSurfaceZ читає Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetMapCell читає Land.Z; GetSurfaceZ читає Land.AverageZ.
- Обидва значення є заввишки. На похилій землі можуть відрізнятися; це не висота статі будинку.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
