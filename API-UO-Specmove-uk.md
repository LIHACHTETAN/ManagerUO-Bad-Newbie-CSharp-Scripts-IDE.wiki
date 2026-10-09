# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Передає один крок кроку безпосередньо bridge.

## Точний синтаксис

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Параметри

- `direction` — Integer; direction & 7 дає 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Необов'язковий Integer Boolean: 0/відсутність - ходьба, ненульова - біг.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає bridge.Step(direction & 7, running != 0) і відкидає весь код 0/2/3/4/5/7; зовнішній результат — Unit. Це один крок/поворот, не маршрут. Внутрішнє очікування Step до 10000 мс зберігається, але скрипт не отримує коду підтвердження, відмови чи тайм-ауту.
- Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor із UO.Step. Сам bridge/Player.Walk і сервер все одно перевіряють рух.
- QueueStep в ігровому потоці перевіряє гравця, з’єднання, напрямок, чергу, темп і локальну прохідність. До Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence і Walker, а потім повертає Result разом із цим знімком. Step і StepControlled з очікуванням порівнюють лише збережену пару, не спільні поля іншого запиту; заміна гравця/Walker завершує очікування загальною відмовою. Підтвердження іншої команди не підтверджує цей крок. Поворот без переміщення лишається окремим випадком.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias викликає bridge.Step(direction & 7, running != 0) і відкидає весь код 0/2/3/4/5/7; зовнішній результат — Unit. Це один крок/поворот, не маршрут. Внутрішнє очікування Step до 10000 мс зберігається, але скрипт не отримує коду підтвердження, відмови чи тайм-ауту.

ExecuteLegacyManualAlias викликає bridge.Step(direction&7,running!=0), потім відкидає повертається 1/0. Це один крок, не шлях до координати.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep в ігровому потоці перевіряє гравця, з’єднання, напрямок, чергу, темп і локальну прохідність. До Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence і Walker, а потім повертає Result разом із цим знімком. Step і StepControlled з очікуванням порівнюють лише збережену пару, не спільні поля іншого запиту; заміна гравця/Walker завершує очікування загальною відмовою. Підтвердження іншої команди не підтверджує цей крок. Поворот без переміщення лишається окремим випадком.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Step`.

#### 3. QueueStep

QueueStep в ігровому потоці перевіряє гравця, з’єднання, напрямок, чергу, темп і локальну прохідність. До Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence і Walker, а потім повертає Result разом із цим знімком. Step і StepControlled з очікуванням порівнюють лише збережену пару, не спільні поля іншого запиту; заміна гравця/Walker завершує очікування загальною відмовою. Підтвердження іншої команди не підтверджує цей крок. Поворот без переміщення лишається окремим випадком.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `QueueStep`.

Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor із UO.Step. Сам bridge/Player.Walk і сервер все одно перевіряють рух.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Передає один крок кроку безпосередньо bridge.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Передає один крок кроку безпосередньо bridge.

    # Передає один крок кроку безпосередньо bridge.
    UO.Specmove(0)
End Sub
```

**Пояснення параметрів і виконання:**

- Передає один крок кроку безпосередньо bridge.

### Явний варіант

```vb
# Явний варіант
#
# Передає один крок кроку безпосередньо bridge.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає bridge.Step(direction&7,running!=0), потім відкидає
    # повертається 1/0. Це один крок, не шлях до координати.

    # ExecuteLegacyManualAlias викликає bridge.Step(direction&7,running!=0), потім відкидає повертається 1/0. Це один крок, не шлях до координати.
    UO.Specmove(2, 1)
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає bridge.Step(direction&7,running!=0), потім відкидає повертається 1/0. Це один крок, не шлях до координати.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Передає один крок кроку безпосередньо bridge.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Гілка не виконує умови runtime-MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor з
    # UO.Step. Сам bridge/Player.Walk і сервер все одно перевіряють рух.

    # Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor із UO.Step. Сам bridge/Player.Walk і сервер все одно перевіряють рух.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Пояснення параметрів і виконання:**

- Гілка не виконує runtime-умови MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor із UO.Step. Сам bridge/Player.Walk і сервер все одно перевіряють рух.

## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи — ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування шарда. Режими швидкості сервера та політ враховуються окремо. Таймери скрипту можуть сповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують спільну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують залишок паузи після запиту кроку. Після затримки немає прискореної серії для компенсації пропущених кадрів. Підтвердження, перешкоди й поганий зв’язок можуть сповільнити рух.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
