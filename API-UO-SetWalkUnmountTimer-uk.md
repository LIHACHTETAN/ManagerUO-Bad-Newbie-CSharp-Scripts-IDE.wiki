# UO.SetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Режим: ходьба пішки. Задає інтервал кроку для уповільнення або повернення стандартної швидкості. Прискорити рух понад стандартний темп не можна.

## Точний синтаксис

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```

## Параметри

- `Value` — Обов’язкове ціле число мілісекунд, 400..2000. Менші значення, зокрема нуль і від’ємні, стають 400; більші за 2000 стають 2000.

## Повертає

Unit — значення немає. Викликайте окремим рядком. Застосоване число можна прочитати через UO.GetWalkUnmountTimer(). Це не підтвердження кроку.

## Поведінка

- Змінюється лише цей режим; решта трьох мають окремі таймери. Команда не рухає персонажа, не садить верхи й не обирає біг або ходьбу.
- Налаштування спільне для ручного руху, маршрутів карти та скриптів цього клієнта. Зберігайте й відновлюйте тимчасову зміну; не змінюйте її одночасно з кількох процедур.
- Серверний режим швидкості й політ також впливають на вибір режиму руху. Перешкоди, повороти, підтвердження сервера та зв’язок можуть збільшити час. Пропущені кадри не спричиняють прискореної серії пакетів.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від виклику до результату

Режим: ходьба пішки. Задає інтервал кроку для уповільнення або повернення стандартної швидкості. Прискорити рух понад стандартний темп не можна.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Перетворює Value на Integer та обмежує його. SetMovementTimers передає чотири інтервали на ігровий потік. ConfigureYokoMovementTimers повторно перевіряє межі.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Перетворює Value на Integer та обмежує його. SetMovementTimers передає чотири інтервали на ігровий потік. ConfigureYokoMovementTimers повторно перевіряє межі.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Перетворює Value на Integer та обмежує його. SetMovementTimers передає чотири інтервали на ігровий потік. ConfigureYokoMovementTimers повторно перевіряє межі.

Код проєкту: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; функція `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk перевіряє інтервал, ліміт черги й час наступного дозволеного запиту. Вищий FPS не скорочує цей інтервал. Саме налаштування не надсилає пакет руху.

Код проєкту: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; функція `Walk`.

PlayerMobile.Walk перевіряє інтервал, ліміт черги й час наступного дозволеного запиту. Вищий FPS не скорочує цей інтервал. Саме налаштування не надсилає пакет руху.


## Приклади

### Повернути стандартну швидкість

```vb
# Повернути стандартну швидкість
#
# Режим: ходьба пішки. Задає інтервал кроку для уповільнення або повернення стандартної
# швидкості. Прискорити рух понад стандартний темп не можна.
#
# Unit — значення немає. Викликайте окремим рядком. Застосоване число можна прочитати через
# UO.GetWalkUnmountTimer(). Це не підтвердження кроку.

SUB Main()
    # Value=400 мс відновлює цей режим, не запускаючи маршрут і не змінюючи решту режимів.

    # Value=400 мс відновлює цей режим, не запускаючи маршрут і не змінюючи решту режимів.
    UO.SetWalkUnmountTimer(400)
END SUB
```

**Пояснення параметрів і виконання:**

- Value=400 мс відновлює цей режим, не запускаючи маршрут і не змінюючи решту режимів.

### Тимчасово уповільнити запит руху

```vb
# Тимчасово уповільнити запит руху
#
# Режим: ходьба пішки. Задає інтервал кроку для уповільнення або повернення стандартної
# швидкості. Прискорити рух понад стандартний темп не можна.
#
# Unit — значення немає. Викликайте окремим рядком. Застосоване число можна прочитати через
# UO.GetWalkUnmountTimer(). Це не підтвердження кроку.

SUB Main()
    # Value=500 додає 100 мс. Direction=2 — схід; Running=FALSE. Оберіть вільний напрямок; для
    # режиму верхи вже треба сидіти верхи. Step повертає 7 за підтверджений запит або лише поворот;
    # це не Boolean і не доказ переходу в іншу клітинку. FINALLY відновлює інтервал після звичайного
    # завершення або обробки помилки.

    # Тимчасово уповільнити запит руху
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(500)
        # Direction=2, Running=FALSE; 7: confirmed / turn only.
        VAR result = UO.Step(2, FALSE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Пояснення параметрів і виконання:**

- Value=500 додає 100 мс. Direction=2 — схід; Running=FALSE. Оберіть вільний напрямок; для режиму верхи вже треба сидіти верхи. Step повертає 7 за підтверджений запит або лише поворот; це не Boolean і не доказ переходу в іншу клітинку. FINALLY відновлює інтервал після звичайного завершення або обробки помилки.

### Перевірити нижню межу

```vb
# Перевірити нижню межу
#
# Режим: ходьба пішки. Задає інтервал кроку для уповільнення або повернення стандартної
# швидкості. Прискорити рух понад стандартний темп не можна.
#
# Unit — значення немає. Викликайте окремим рядком. Застосоване число можна прочитати через
# UO.GetWalkUnmountTimer(). Це не підтвердження кроку.

SUB Main()
    # Value=1 обмежується до 400. Приклад не надсилає запит руху й відновлює початкове налаштування.

    # Перевірити нижню межу
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(1)
        VAR applied = UO.GetWalkUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Пояснення параметрів і виконання:**

- Value=1 обмежується до 400. Приклад не надсилає запит руху й відновлює початкове налаштування.

---

[ru](API-UO-SetWalkUnmountTimer) · [en](API-UO-SetWalkUnmountTimer-en) · [uk](API-UO-SetWalkUnmountTimer-uk) · [de](API-UO-SetWalkUnmountTimer-de) · [fr](API-UO-SetWalkUnmountTimer-fr) · [it](API-UO-SetWalkUnmountTimer-it) · [es](API-UO-SetWalkUnmountTimer-es) · [zh-tw](API-UO-SetWalkUnmountTimer-zh-tw) · [ja](API-UO-SetWalkUnmountTimer-ja) · [ko](API-UO-SetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
