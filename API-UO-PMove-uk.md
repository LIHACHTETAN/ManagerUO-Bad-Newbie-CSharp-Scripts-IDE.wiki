# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.

## Точний синтаксис

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Параметри

- `targetX` — Цільовий світовий X.
- `x` — Цільовий світовий X.
- `targetY` — Цільовий світовий Y.
- `y` — Цільовий світовий Y.
- `z` — Третій сумісний аргумент ухвалюється, але ігнорується. Використовуйте MoveXYZ для контролю висоти.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.

## Поведінка

- Це простий рух у бік мети з паузою 75 мс між спробами без повноцінного пошуку обходу. Для нових сценаріїв із перешкодами використовуйте NewMoveXY.
- Якщо за 30 секунд не досягнуто точних X/Y, виводиться повідомлення. З результату Unit не можна здобути успіх; порівнюйте координати.
- MoveOff забороняє клавішні кроки цієї команди, MoveOn знову дозволяє. PMove при вимкненому русі все одно може чекати до краю.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. PMove

Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.

Зареєстровані форми:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

Це простий рух у бік мети з паузою 75 мс між спробами без повноцінного пошуку обходу. Для нових сценаріїв із перешкодами використовуйте NewMoveXY.

Перевірений фрагмент C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `PMove`.

#### 2. PMove

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Якщо за 30 секунд не досягнуто точних X/Y, виводиться повідомлення. З результату Unit не можна здобути успіх; порівнюйте координати.

Перевірений фрагмент C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `PMove`.

#### 3. MakeStepByKey

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

MoveOff забороняє клавішні кроки цієї команди, MoveOn знову дозволяє. PMove при вимкненому русі все одно може чекати до краю.

Перевірений фрагмент C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `MakeStepByKey`.

#### 4. Wait

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

MoveOff забороняє клавішні кроки цієї команди, MoveOn знову дозволяє. PMove при вимкненому русі все одно може чекати до краю.

Перевірений фрагмент C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Wait`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.


## Приклади

### Пройти сусідню клітку

```vb
# Пройти сусідню клітку
#
# Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # x/y задають призначення. MoveOn дозволяє клавішні кроки.
    # PMove не повертає число: позиція читається окремо.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Пояснення параметрів і виконання:**

- x/y задають призначення. MoveOn дозволяє клавішні кроки.
- PMove не повертає число: позиція читається окремо.

### Перевірити результат за координатами

```vb
# Перевірити результат за координатами
#
# Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # Замініть 1445/1690 своєю доступною точкою.
    # Перевірка порівнює обидві координати; Unit не підходить для IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Замініть 1445/1690 своєю доступною точкою.
- Перевірка порівнює обидві координати; Unit не підходить для IF UO.PMove(...).

### Сумісна форма з третім аргументом

```vb
# Сумісна форма з третім аргументом
#
# Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # X/Y збігаються з поточними, тому йти не потрібно.
    # z=20 ігнорується та не піднімає на верхній поверх. Для цього потрібний MoveXYZ із реальною точкою
    # сходи.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Пояснення параметрів і виконання:**

- X/Y збігаються з поточними, тому йти не потрібно.
- z=20 ігнорується та не піднімає на верхній поверх. Для цього потрібний MoveXYZ із реальною точкою сходів.

## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи — ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування шарда. Режими швидкості сервера та політ враховуються окремо. Таймери скрипту можуть сповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують спільну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують залишок паузи після запиту кроку. Після затримки немає прискореної серії для компенсації пропущених кадрів. Підтвердження, перешкоди й поганий зв’язок можуть сповільнити рух.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
