# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє прапор бігу в останньому відомому напрямку mobile.

## Точний синтаксис

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.

## Повертає

Integer 1 - завантажений mobile має ознаку Direction.Running. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє прапор бігу в останньому відомому напрямку mobile.

Зареєстровані форми:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetRun

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetRun`.

Integer 1 - завантажений mobile має ознаку Direction.Running. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє прапор бігу в останньому відомому напрямку mobile.
#
# Integer 1 - завантажений mobile має ознаку Direction.Running. Integer 0 - ознака
# відсутній, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може
# зберегтися після зупинки. Це не активність маршруту, не швидкість та не кількість
# кроків, що залишилися. Для руху self також використовуйте Moving().

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість
    # і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
- Останній прапор бігу може залишитися після зупинки. Це не активність маршруту, не швидкість і не кількість кроків, що залишилися. Для руху self також використовуйте Moving().

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Перевіряє прапор бігу в останньому відомому напрямку mobile.
#
# Integer 1 - завантажений mobile має ознаку Direction.Running. Integer 0 - ознака
# відсутній, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може
# зберегтися після зупинки. Це не активність маршруту, не швидкість та не кількість
# кроків, що залишилися. Для руху self також використовуйте Moving().

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля Direction.Running. Дані оновлюються лише після отримання
    # відповідного стану клієнта.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
- Результат відноситься до поля Direction.Running. Дані оновлюються після отримання відповідного стану клієнтом.

### Порівняти стан до та після паузи

```vb
# Порівняти стан до та після паузи
#
# Перевіряє прапор бігу в останньому відомому напрямку mobile.
#
# Integer 1 - завантажений mobile має ознаку Direction.Running. Integer 0 - ознака
# відсутній, об'єкт не є mobile, невідомий чи видалений. Останній прапор бігу може
# зберегтися після зупинки. Це не активність маршруту, не швидкість та не кількість
# кроків, що залишилися. Для руху self також використовуйте Moving().

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна
    # передплати на серверні події.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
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

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
