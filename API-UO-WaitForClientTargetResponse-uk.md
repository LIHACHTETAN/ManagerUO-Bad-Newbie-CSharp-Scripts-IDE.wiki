# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.

## Точний синтаксис

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Параметри

- `MaxWaitTimeMS` — Максимальний час у мілісекундах. 0 та негативні значення дають одну перевірку, без нескінченного очікування.

## Повертає

Integer 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно перевіряйте довжину ClientTargetResponse. При 0 курсор не закривається автоматично.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Очікування проходить у потоці скрипта з інтервалом до 25 мс та переривається зупинкою скрипта.
- Без попереднього ClientRequest* новий вибір не розпочинається.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.

Зареєстровані форми:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

Очікування проходить у потоці скрипта з інтервалом до 25 мс та переривається зупинкою скрипта.

Перевірений фрагмент C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Без попереднього ClientRequest* новий вибір не розпочинається.

Перевірений фрагмент C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitForClientTargetResponse`.

Integer 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно перевіряйте довжину ClientTargetResponse. При 0 курсор не закривається автоматично.


## Приклади

### Вибрати предмет чи персонажа

```vb
# Вибрати предмет чи персонажа
#
# Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно
# перевіряйте довжину ClientTargetResponse. При 0 курсор не закривається автоматично.

SUB Main()
    # 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
    # Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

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
# Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно
# перевіряйте довжину ClientTargetResponse. При 0 курсор не закривається автоматично.

SUB Main()
    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z. У тайла світу serial result [0] дорівнює 0.
    # Тип, координати та serial – окремі поля. Індексу статичного шару у цьому масиві немає.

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
# Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно
# перевіряйте довжину ClientTargetResponse. При 0 курсор не закривається автоматично.

SUB Main()
    # CancelTarget скасовує локальний вибір; callback повертає порожній результат.
    # ClientTargetResponsePresent дає 1, але довжина масиву дорівнює 0. Не звертайтесь до result[0] без
    # перевірки довжини.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
