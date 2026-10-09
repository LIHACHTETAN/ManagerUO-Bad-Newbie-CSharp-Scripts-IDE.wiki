# UO.CanChangeName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє відомий клієнту ознаку можливості перейменувати mobile.

## Точний синтаксис

```text
UO.CanChangeName(id:Any) -> Integer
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

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. CanChangeName

Перевіряє відомий клієнту ознаку можливості перейменувати mobile. У цій стадії викликаються `CanChangeName`. Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає. Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

```csharp
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CanChangeName`.

#### 2. CanChangeName

Метод `CanChangeName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CanChangeName`.

Підсумок зовнішньої команди: Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє відомий клієнту ознаку можливості перейменувати mobile.
#
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не
# є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для
# вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято
# сервером.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує
    # об'єкт і не гарантує, що наступний запит буде прийнято сервером.

    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    VAR state = UO.CanChangeName('self')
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
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не
# є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для
# вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято
# сервером.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля IsRenamable. Дані оновлюються після отримання відповідного стану
    # клієнтом.

    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.CanChangeName(target)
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
# Integer 1 - завантажений mobile має ознаку IsRenamable. Integer 0 — ознака відсутня, об'єкт не
# є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для
# вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято
# сервером.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата
    # серверних подій.

    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.CanChangeName(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.CanChangeName(target)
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

[ru](API-UO-CanChangeName) · [en](API-UO-CanChangeName-en) · [uk](API-UO-CanChangeName-uk) · [de](API-UO-CanChangeName-de) · [fr](API-UO-CanChangeName-fr) · [it](API-UO-CanChangeName-it) · [es](API-UO-CanChangeName-es) · [zh-tw](API-UO-CanChangeName-zh-tw) · [ja](API-UO-CanChangeName-ja) · [ko](API-UO-CanChangeName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
