# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє прапор жовтої лінії здоров'я mobile.

## Точний синтаксис

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.
- `MobID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Аргумент обов'язковий; для себе передайте self.

## Повертає

Integer 1 - завантажений mobile має ознаку IsYellowHits. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це серверний/сумісний прапор, а не колір теми IDE та не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- Це серверний/сумісний прапор, а не колір теми IDE та не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє прапор жовтої лінії здоров'я mobile.

Зареєстровані форми:
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetYellowBar`.

Integer 1 - завантажений mobile має ознаку IsYellowHits. Integer 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це серверний/сумісний прапор, а не колір теми IDE та не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.


## Приклади

### Перевірити власний стан

```vb
# Перевірити власний стан
#
# Перевіряє прапор жовтої лінії здоров'я mobile.
#
# Integer 1 - завантажений mobile має ознаку IsYellowHits. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це серверний/сумісний прапор, а не колір
# теми IDE та не кількість HP. Відсутність прапора не доводить вразливість: сервер може
# позначати захист інакше.

SUB Main()
    # Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
    # Це серверний/сумісний прапор, а не колір теми IDE та не кількість HP. Відсутність прапора не
    # доводить вразливість: сервер може означати захист інакше.

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргумент self явно вибирає свого персонажа. state – тільки 1/0.
- Це серверний/сумісний прапор, а не колір теми IDE та не кількість HP. Відсутність прапора не доводить уразливість: сервер може позначати захист інакше.

### Перевірити вибраного mobile

```vb
# Перевірити вибраного mobile
#
# Перевіряє прапор жовтої лінії здоров'я mobile.
#
# Integer 1 - завантажений mobile має ознаку IsYellowHits. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це серверний/сумісний прапор, а не колір
# теми IDE та не кількість HP. Відсутність прапора не доводить вразливість: сервер може
# позначати захист інакше.

SUB Main()
    # IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання
    # на мінливий lasttarget.
    # Результат відноситься до поля IsYellowHits. Дані оновлюються лише після отримання
    # відповідного стану клієнта.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на мінливий lasttarget.
- Результат відноситься до поля IsYellowHits. Дані оновлюються після отримання відповідного стану клієнтом.

### Порівняти стан до та після паузи

```vb
# Порівняти стан до та після паузи
#
# Перевіряє прапор жовтої лінії здоров'я mobile.
#
# Integer 1 - завантажений mobile має ознаку IsYellowHits. Integer 0 — ознака відсутня,
# об'єкт не є mobile, невідомий або видалений. Це серверний/сумісний прапор, а не колір
# теми IDE та не кількість HP. Відсутність прапора не доводить вразливість: сервер може
# позначати захист інакше.

SUB Main()
    # WAIT(500) - пауза в мілісекундах. Після цього окремо перевіряється, що mobile ще існує.
    # Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна
    # передплати на серверні події.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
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

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
