# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє, чи є об'єкт mobile: NPC, монстр або персонаж гравця, включаючи self.

## Точний синтаксис

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Тільки у IsNpc також зареєстрована форма без аргументів: використовується self.
- `ObjID` — Обов'язковий serial/ID конкретного об'єкта: Integer, hex-Рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відчиняє. Тільки у IsNpc також зареєстрована форма без аргументів: використовується self.

## Повертає

Integer 1 – завантажений, не видалений mobile. Integer 0 — невідомий предмет serial або віддалений об'єкт. Назва IsNPC не означає "тільки неігровий персонаж": власний персонаж та інші гравці теж дають 1.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінитися.
- IsNpc та IsNPC – одне ім'я без урахування регістру. За цим результатом не можна надійно відрізнити гравця від NPC; правила такого розрізнення залежить від сервера.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. IsNpc

Перевіряє, чи є об'єкт mobile: NPC, монстр або персонаж гравця, включаючи self.

Зареєстровані форми:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.

Перевірений фрагмент C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsNpc`.

#### 2. IsNpc

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Результат відноситься до моменту читання. Після WAIT або іншої дії об'єкт та його прапори можуть змінюватись.

Перевірений фрагмент C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsNpc`.

#### 3. IsNpc

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

IsNpc та IsNPC – одне ім'я без урахування регістру. За цим результатом не можна надійно відрізнити гравця від NPC; правила такого розрізнення залежить від сервера.

Перевірений фрагмент C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `IsNpc`.

#### 4. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

IsNpc та IsNPC – одне ім'я без урахування регістру. За цим результатом не можна надійно відрізнити гравця від NPC; правила такого розрізнення залежить від сервера.

Перевірений фрагмент C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 5. IsNpc

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

IsNpc та IsNPC – одне ім'я без урахування регістру. За цим результатом не можна надійно відрізнити гравця від NPC; правила такого розрізнення залежить від сервера.

Перевірений фрагмент C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsNpc`.

Integer 1 – завантажений, не видалений mobile. Integer 0 — невідомий предмет serial або віддалений об'єкт. Назва IsNPC не означає "тільки неігровий персонаж": власний персонаж та інші гравці теж дають 1.


## Приклади

### Перевірити власний персонаж

```vb
# Перевірити власний персонаж
#
# Перевіряє, чи є об'єкт mobile: NPC, монстр або персонаж гравця, включаючи self.
#
# Integer 1 – завантажений, не видалений mobile. Integer 0 - предмет, невідомий serial або
# віддалений об'єкт. Назва IsNPC не означає "тільки неігровий персонаж": власний персонаж
# та інші гравці теж дають 1.

SUB Main()
    # Порожні дужки вибирають self. mobile - 1/0, а не serial персонажа.
    # Свого персонажа ця команда не відкидає.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожні дужки вибирають self. mobile - 1/0, а не serial персонажа.
- Свого персонажа ця команда не відкидає.

### Розрізнити mobile, предмет та невідому мету

```vb
# Розрізнити mobile, предмет та невідому мету
#
# Перевіряє, чи є об'єкт mobile: NPC, монстр або персонаж гравця, включаючи self.
#
# Integer 1 – завантажений, не видалений mobile. Integer 0 - предмет, невідомий serial або
# віддалений об'єкт. Назва IsNPC не означає "тільки неігровий персонаж": власний персонаж
# та інші гравці теж дають 1.

SUB Main()
    # lasttarget має бути обраний заздалегідь. Exists спочатку відокремлює невідомий об'єкт.
    # Друга перевірка отримує serial target. Вона не класифікує гравця як ворога.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- lasttarget має бути обраний заздалегідь. Exists спочатку відокремлює невідомий об'єкт.
- Друга перевірка отримує serial target. Вона не класифікує гравця як ворога.

### Читати хіти тільки у mobile

```vb
# Читати хіти тільки у mobile
#
# Перевіряє, чи є об'єкт mobile: NPC, монстр або персонаж гравця, включаючи self.
#
# Integer 1 – завантажений, не видалений mobile. Integer 0 - предмет, невідомий serial або
# віддалений об'єкт. Назва IsNPC не означає "тільки неігровий персонаж": власний персонаж
# та інші гравці теж дають 1.

SUB Main()
    # Спочатку перевіряється тип об'єкта, потім читаються відомі клієнту поля HP.
    # Чужі хіти можуть бути нормалізовані сервером. IsNpc не вимагає повного статусу.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку перевіряється тип об'єкта, потім читаються відомі клієнту поля HP.
- Чужі хіти можуть бути нормалізовані сервером. IsNpc не вимагає повного статусу.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
