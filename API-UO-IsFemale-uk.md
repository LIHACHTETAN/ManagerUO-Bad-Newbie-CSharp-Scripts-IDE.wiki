# UO.IsFemale

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє ознаку жіночої статі mobile.

## Точний синтаксис

```text
UO.IsFemale(ObjID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.

## Повертає

Integer 1 - завантажений mobile має ознаку IsFemale. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Не визначає раси, імені, віку або типу власника об'єкта.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Не визначає раси, імені, віку або типу власника об'єкта.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє ознаку жіночої статі mobile.

Зареєстровані форми:
```text
UO.IsFemale(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. IsFemale

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsFemale`.

Integer 1 - завантажений mobile має ознаку IsFemale. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Не визначає раси, імені, віку або типу власника об'єкта.


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє ознаку жіночої статі mobile.
#
# Integer 1 - завантажений mobile має ознаку IsFemale. Integer 0 — ознака відсутня, об'єкт
# не є mobile, невідомий або видалений. Не визначає расу, ім'я, вік чи тип власника
# об'єкт.

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Не визначає раси, імені, віку або типу власника об'єкта.

    VAR state = UO.IsFemale('self')
    IF state THEN
        UO.Print('Female flag is set')
    ELSE
        UO.Print('Female flag is not set')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
- Не визначає раси, імені, віку або типу власника об'єкта.

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Перевіряє ознаку жіночої статі mobile.
#
# Integer 1 - завантажений mobile має ознаку IsFemale. Integer 0 — ознака відсутня, об'єкт
# не є mobile, невідомий або видалений. Не визначає расу, ім'я, вік чи тип власника
# об'єкт.

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля IsFemale. Дані оновлюються лише після отримання
    # відповідного стану клієнта.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsFemale(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
- Результат відноситься до поля IsFemale. Дані оновлюються після отримання відповідного стану клієнтом.

### Порівняти стан до та після паузи

```vb
# Порівняти стан до та після паузи
#
# Перевіряє ознаку жіночої статі mobile.
#
# Integer 1 - завантажений mobile має ознаку IsFemale. Integer 0 — ознака відсутня, об'єкт
# не є mobile, невідомий або видалений. Не визначає расу, ім'я, вік чи тип власника
# об'єкт.

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна
    # передплати на серверні події.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsFemale(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsFemale(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
- Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата серверних подій.

---

[ru](API-UO-IsFemale) · [en](API-UO-IsFemale-en) · [uk](API-UO-IsFemale-uk) · [de](API-UO-IsFemale-de) · [fr](API-UO-IsFemale-fr) · [it](API-UO-IsFemale-it) · [es](API-UO-IsFemale-es) · [zh-tw](API-UO-IsFemale-zh-tw) · [ja](API-UO-IsFemale-ja) · [ko](API-UO-IsFemale-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
