# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє бойову стійку mobile.

## Точний синтаксис

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.

## Повертає

Integer 1 - завантажений mobile має ознаку InWarMode. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє бойову стійку mobile.

Зареєстровані форми:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WarMode

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WarMode`.

#### 3. WarMode

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

Перевірений фрагмент C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WarMode`.

#### 4. IsWarMode

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

Перевірений фрагмент C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsWarMode`.

#### 5. WarMode

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

Перевірений фрагмент C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WarMode`.

#### 6. WarMode

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

Перевірений фрагмент C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WarMode`.

Integer 1 - завантажений mobile має ознаку InWarMode. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє бойову стійку mobile.
#
# Integer 1 - завантажений mobile має ознаку InWarMode. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Не повідомляє, кого атакує персонаж, і не
# включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму
    # обмежено отриманими від сервера даними.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
- Не повідомляє, кого атакує персонаж і не включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Перевіряє бойову стійку mobile.
#
# Integer 1 - завантажений mobile має ознаку InWarMode. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Не повідомляє, кого атакує персонаж, і не
# включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля InWarMode. Дані оновлюються лише після отримання
    # відповідного стану клієнта.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
- Результат відноситься до поля InWarMode. Дані оновлюються після отримання відповідного стану клієнтом.

### Порівняти стан до та після паузи

```vb
# Порівняти стан до та після паузи
#
# Перевіряє бойову стійку mobile.
#
# Integer 1 - завантажений mobile має ознаку InWarMode. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Не повідомляє, кого атакує персонаж, і не
# включає бойовий режим. Читання чужого режиму обмежено отриманими від сервера даними.

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна
    # передплати на серверні події.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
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

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
