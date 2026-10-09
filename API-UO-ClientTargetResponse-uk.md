# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Копіює результат останнього локального ClientRequest* масив.

## Точний синтаксис

```text
UO.ClientTargetResponse() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array з п'яти Integer: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або невідповідному виборі. відсутні hue, map, індекс статичного шару та ознака land/static. Це не об'єкт із іменованими полями.

## Поведінка

- Читання не споживає результату: його можна прочитати повторно. Новий ClientRequest* замінює його.
- Завжди перевіряйте GetArrayLength(result)=5 перед зверненням за індексами.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Копіює результат останнього локального ClientRequest* масив. У цій стадії викликаються `ClientTargetResponse`. Читання не споживає результату: його можна прочитати повторно. Новий ClientRequest* замінює його. Завжди перевіряйте GetArrayLength(result)=5 перед зверненням за індексами.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

Метод `ClientTargetResponse` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClientTargetResponse`.

Підсумок зовнішньої команди: Array з п'яти Integer: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або невідповідному виборі. відсутні hue, map, індекс статичного шару та ознака land/static. Це не об'єкт із іменованими полями.


## Приклади

### Вибрати предмет чи персонажа

```vb
# Вибрати предмет чи персонажа
#
# Копіює результат останнього локального ClientRequest* масив.
#
# Array з п'яти Integer: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або
# невідповідному виборі. відсутні hue, map, індекс статичного шару та ознака land/static. Це не
# об'єкт із іменованими полями.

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
# Копіює результат останнього локального ClientRequest* масив.
#
# Array з п'яти Integer: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або
# невідповідному виборі. відсутні hue, map, індекс статичного шару та ознака land/static. Це не
# об'єкт із іменованими полями.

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
# Копіює результат останнього локального ClientRequest* масив.
#
# Array з п'яти Integer: [0]=serial об'єкта (0 у землі/статики), [1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z. Порожній масив повертається до вибору після скидання новим запитом, при скасуванні або
# невідповідному виборі. відсутні hue, map, індекс статичного шару та ознака land/static. Це не
# об'єкт із іменованими полями.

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
