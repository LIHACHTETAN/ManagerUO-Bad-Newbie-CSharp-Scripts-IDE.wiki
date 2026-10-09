# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє, чи отримано відповідь на останній локальний запит вибору.

## Точний синтаксис

```text
UO.ClientTargetResponsePresent() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer 1 - callback вже відповів, включаючи скасування; 0 – новий вибір ще не завершено. Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає порожній Array.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Не означає наявність серверного прицілу і описує чергу WaitTarget.
- Читання результату не скидає цей прапор; його скидає наступний ClientRequest*.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Перевіряє, чи отримано відповідь на останній локальний запит вибору. У цій стадії викликаються `ClientTargetResponsePresent`. Не означає наявність серверного прицілу і описує чергу WaitTarget. Читання результату не скидає цей прапор; його скидає наступний ClientRequest*.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

Метод `ClientTargetResponsePresent` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClientTargetResponsePresent`.

Підсумок зовнішньої команди: Integer 1 - callback вже відповів, включаючи скасування; 0 – новий вибір ще не завершено. Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає порожній Array.


## Приклади

### Вибрати предмет чи персонажа

```vb
# Вибрати предмет чи персонажа
#
# Перевіряє, чи отримано відповідь на останній локальний запит вибору.
#
# Integer 1 - callback вже відповів, включаючи скасування; 0 – новий вибір ще не завершено.
# Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає
# порожній Array.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
    # Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

    # 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

### Прочитати координати вибраного тайлу

```vb
# Прочитати координати вибраного тайлу
#
# Перевіряє, чи отримано відповідь на останній локальний запит вибору.
#
# Integer 1 - callback вже відповів, включаючи скасування; 0 – новий вибір ще не завершено.
# Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає
# порожній Array.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла світу serial result [0] дорівнює 0.
    # Тип, координати та serial – окремі поля. Індексу статичного шару у цьому масиві немає.

    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла світу serial result [0] дорівнює 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла світу serial result [0] дорівнює 0.
- Тип, координати та serial – окремі поля. Індексу статичного шару у цьому масиві немає.

### Скасування є відповіддю, але не об'єктом

```vb
# Скасування є відповіддю, але не об'єктом
#
# Перевіряє, чи отримано відповідь на останній локальний запит вибору.
#
# Integer 1 - callback вже відповів, включаючи скасування; 0 – новий вибір ще не завершено.
# Значення 1 не гарантує наявність об'єкта: при скасуванні ClientTargetResponse повертає
# порожній Array.
#
# Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF
# result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN
# або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат:
# повторний виклик може повторити дію або прочитати змінений стан.

SUB Main()
    # CancelTarget скасовує локальний вибір; callback повертає порожній результат.
    # ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтесь до result[0]
    # без перевірки довжини.

    # CancelTarget скасовує локальний вибір; callback повертає порожній результат.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- CancelTarget скасовує локальний вибір; callback повертає порожній результат.
- ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтесь до result[0] без перевірки довжини.

---

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
