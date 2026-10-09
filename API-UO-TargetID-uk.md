# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ідентифікатор поточного курсору цілі.

## Точний синтаксис

```text
UO.TargetID() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - 32 біта ID курсору, а не serial останнього об'єкта. За відсутності курсору повертається 0. Якщо старший біт встановлено, Integer негативний; Int2Hex зберігає його біти. Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не використовується.

## Поведінка

- LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID — до запиту мети. Ці значення не можна замінювати одне одним.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає ідентифікатор поточного курсору цілі.

Зареєстровані форми:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID — до запиту мети. Ці значення не можна замінювати одне одним.

Перевірений фрагмент C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID — до запиту мети. Ці значення не можна замінювати одне одним.

Перевірений фрагмент C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetTargetCursorId`.

Integer - 32 біта ID курсору, а не serial останнього об'єкта. За відсутності курсору повертається 0. Якщо старший біт встановлено, Integer негативний; Int2Hex зберігає його біти. Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не використовується.


## Приклади

### Вивести ID активного курсору

```vb
# Вивести ID активного курсору
#
# Читає ідентифікатор поточного курсору цілі.
#
# Integer - 32 біта ID курсору, а не serial останнього об'єкта. За відсутності курсору
# повертається 0. Якщо старший біт встановлено, Integer негативний; Int2Hex зберігає його біти.
# Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для
# визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не
# використовується.

SUB Main()
    # Аргументів немає.
    # Int2Hex дозволяє побачити всі біти ID, включаючи старший біт.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає.
- Int2Hex дозволяє побачити всі біти ID, включаючи старший біт.

### Розрізнити два види ID

```vb
# Розрізнити два види ID
#
# Читає ідентифікатор поточного курсору цілі.
#
# Integer - 32 біта ID курсору, а не serial останнього об'єкта. За відсутності курсору
# повертається 0. Якщо старший біт встановлено, Integer негативний; Int2Hex зберігає його біти.
# Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для
# визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не
# використовується.

SUB Main()
    # cursor - ID прицілу, object - serial об'єкта.
    # У TargetToObject передають object, а чи не cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Пояснення параметрів і виконання:**

- cursor - ID прицілу, object - serial об'єкта.
- У TargetToObject передають object, а чи не cursor.

### Перевірити після очікування

```vb
# Перевірити після очікування
#
# Читає ідентифікатор поточного курсору цілі.
#
# Integer - 32 біта ID курсору, а не serial останнього об'єкта. За відсутності курсору
# повертається 0. Якщо старший біт встановлено, Integer негативний; Int2Hex зберігає його біти.
# Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для
# визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не
# використовується.

SUB Main()
    # 1000 - тайм-аут очікування в мілісекундах.
    # Ознакою появи є результат WaitForTarget; знак cursor для цього не перевіряється.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 1000 - тайм-аут очікування в мілісекундах.
- Ознакою появи є результат WaitForTarget; знак cursor для цього не перевіряється.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
