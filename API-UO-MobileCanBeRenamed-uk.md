# UO.MobileCanBeRenamed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє відомий клієнту ознаку можливості перейменувати mobile.

## Точний синтаксис

```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.

## Повертає

Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє відомий клієнту ознаку можливості перейменувати mobile.

Зареєстровані форми:
```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. CanChangeName

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CanChangeName`.

Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє відомий клієнту ознаку можливості перейменувати mobile.
#
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це остання серверна роздільна здатність, наприклад
# для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде
# прийнятий сервером.

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і
    # не гарантує, що наступний запит буде прийнято сервером.

    VAR state = UO.MobileCanBeRenamed('self')
    IF state THEN
        UO.Print('Rename permission flag is present')
    ELSE
        UO.Print('Rename permission flag is absent')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Перевіряє відомий клієнту ознаку можливості перейменувати mobile.
#
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це остання серверна роздільна здатність, наприклад
# для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде
# прийнятий сервером.

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля IsRenamable. Дані оновлюються лише після отримання
    # відповідного стану клієнта.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.MobileCanBeRenamed(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
- Результат відноситься до поля IsRenamable. Дані оновлюються після отримання відповідного стану клієнтом.

### Порівняти стан до та після паузи

```vb
# Порівняти стан до та після паузи
#
# Перевіряє відомий клієнту ознаку можливості перейменувати mobile.
#
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це остання серверна роздільна здатність, наприклад
# для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде
# прийнятий сервером.

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна
    # передплати на серверні події.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.MobileCanBeRenamed(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.MobileCanBeRenamed(target)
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

[ru](API-UO-MobileCanBeRenamed) · [en](API-UO-MobileCanBeRenamed-en) · [uk](API-UO-MobileCanBeRenamed-uk) · [de](API-UO-MobileCanBeRenamed-de) · [fr](API-UO-MobileCanBeRenamed-fr) · [it](API-UO-MobileCanBeRenamed-it) · [es](API-UO-MobileCanBeRenamed-es) · [zh-tw](API-UO-MobileCanBeRenamed-zh-tw) · [ja](API-UO-MobileCanBeRenamed-ja) · [ko](API-UO-MobileCanBeRenamed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
