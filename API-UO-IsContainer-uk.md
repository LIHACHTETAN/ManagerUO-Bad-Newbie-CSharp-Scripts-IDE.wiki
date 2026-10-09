# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє прапор Container у tiledata графічного типу завантаженого предмета.

## Точний синтаксис

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Параметри

- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє.

## Повертає

Integer 1 - відомий предмет має ознаку контейнера в даних його graphic. Integer 0 — такої ознаки немає, об'єкт є mobile, невідомий чи видалений. Це не кількість речей у контейнері, не ознака відкритого гампа та не підтвердження доступу до вмісту.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє прапор Container у tiledata графічного типу завантаженого предмета.

Зареєстровані форми:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. IsContainer

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsContainer`.

Integer 1 - відомий предмет має ознаку контейнера в даних його graphic. Integer 0 — такої ознаки немає, об'єкт є mobile, невідомий чи видалений. Це не кількість речей у контейнері, не ознака відкритого гампа та не підтвердження доступу до вмісту.


## Приклади

### Перевірити останній використаний предмет

```vb
# Перевірити останній використаний предмет
#
# Перевіряє прапор Container у tiledata графічного типу завантаженого предмета.
#
# Integer 1 — відомий предмет має ознаку контейнера в даних його graphic. Integer 0
# такого ознаки немає, об'єкт є mobile, невідомий чи видалений. Це не кількість речей у
# контейнері, не ознака відкритого гампа та не підтвердження доступу до вмісту.

SUB Main()
    # item - serial об'єкта lastobject, а не його type.
    # Команда читає лише ознаку контейнера та не відкриває його.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- item - serial об'єкта lastobject, а не його type.
- Команда читає лише ознаку контейнера та не відкриває його.

### Вибрати контейнер перед пошуком

```vb
# Вибрати контейнер перед пошуком
#
# Перевіряє прапор Container у tiledata графічного типу завантаженого предмета.
#
# Integer 1 — відомий предмет має ознаку контейнера в даних його graphic. Integer 0
# такого ознаки немає, об'єкт є mobile, невідомий чи видалений. Це не кількість речей у
# контейнері, не ознака відкритого гампа та не підтвердження доступу до вмісту.

SUB Main()
    # bag повинен бути вибраний заздалегідь і вміст повинен бути відомий клієнту.
    # FindType отримує золото type, будь-який hue і serial контейнера. Порожній результат не доводить,
    # що серверний контейнер порожній.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- bag повинен бути вибраний заздалегідь і вміст повинен бути відомий клієнту.
- FindType отримує золото type, будь-який hue і serial контейнера. Порожній результат не доводить, що серверний контейнер порожній.

### Окремо перевірити наявність та класифікацію

```vb
# Окремо перевірити наявність та класифікацію
#
# Перевіряє прапор Container у tiledata графічного типу завантаженого предмета.
#
# Integer 1 — відомий предмет має ознаку контейнера в даних його graphic. Integer 0
# такого ознаки немає, об'єкт є mobile, невідомий чи видалений. Це не кількість речей у
# контейнері, не ознака відкритого гампа та не підтвердження доступу до вмісту.

SUB Main()
    # Exists і IsContainer відповідають різні питання про одному serial.
    # При непридатних або ще недоступних класифікація tiledata може відрізнятися від очікуваної; не
    # використовуйте її як перевірку прав на скриню.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Пояснення параметрів і виконання:**

- Exists і IsContainer відповідають різні питання про одному serial.
- При непридатних або ще недоступних класифікація tiledata може відрізнятися від очікуваної; не використовуйте її як перевірку прав на скриню.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
