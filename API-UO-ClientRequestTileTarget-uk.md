# UO.ClientRequestTileTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.

## Точний синтаксис

```text
UO.ClientRequestTileTarget() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

## Поведінка

- Попередній результат runtime скидається. Команда повертає одразу, не чекаючи кліка.
- Результат читається через ClientTargetResponse після WaitForClientTargetResponse чи ClientTargetResponsePresent.
- Зупинка процедури, що виконується, знімає приціл, що належить їй, у найближчому кадрі. Якщо інший запит замінив курсор, його скасування не зачіпає.
- Один приціл інтерфейсу клієнта не можна одночасно використовувати для двох незалежних ручних виборів. Не запускайте новий запит, доки не обробили попередній запит.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну. У цій стадії викликаються `RequestClientTarget`. Попередній результат runtime скидається. Команда повертає одразу, не чекаючи кліка. Результат читається через ClientTargetResponse після WaitForClientTargetResponse чи ClientTargetResponsePresent. Зупинка процедури, що виконується, знімає приціл, що належить їй, у найближчому кадрі. Якщо інший запит замінив курсор, його скасування не зачіпає. Один приціл інтерфейсу клієнта не можна одночасно використовувати для двох незалежних ручних виборів. Не запускайте новий запит, доки не обробили попередній запит.

```csharp
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

Метод `RequestClientTarget` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `ReleaseObjectSelection`.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequestClientTarget`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.


## Приклади

### Вибрати предмет чи персонажа

```vb
# Вибрати предмет чи персонажа
#
# Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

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
# Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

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
# Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як
# true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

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

[ru](API-UO-ClientRequestTileTarget) · [en](API-UO-ClientRequestTileTarget-en) · [uk](API-UO-ClientRequestTileTarget-uk) · [de](API-UO-ClientRequestTileTarget-de) · [fr](API-UO-ClientRequestTileTarget-fr) · [it](API-UO-ClientRequestTileTarget-it) · [es](API-UO-ClientRequestTileTarget-es) · [zh-tw](API-UO-ClientRequestTileTarget-zh-tw) · [ja](API-UO-ClientRequestTileTarget-ja) · [ko](API-UO-ClientRequestTileTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
