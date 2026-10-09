# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю. Це дія, а UO.Flying() тільки перевіряє стан. Команда стане в нагоді перед маршрутом, що вимагає певного режиму.

## Точний синтаксис

```text
UO.ToggleFly() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Це не є TRUE/FALSE і не підтвердження сервера. Фактичний результат перевіряйте через UO.Flying() після обробки серверної відповіді.

## Поведінка

- Єдина форма - UO.ToggleFly(), без ID, координат та параметра TRUE/FALSE. Належить до свого персонажа; політ іншого mobile не можна змінити.
- Надсилає запит 0xBF з підкомандою 0x0032. Сам виклик не перевіряє расу, версію протоколу, дозволу сервера та поточний режим; вибирайте його для власного Gargoyle на сервері з підтримкою польоту.
- Сервер може відмовити, а оновлення стану надходить пізніше. Не викликайте ToggleFly у циклі очікування: повторний запит може скасувати попереднє перемикання. Надішліть один запит і читайте Flying до тайм-ауту.
- Висота Z та ознака польоту – різні дані. UO.Flying() повертає Integer 1/TRUE або 0/FALSE; FALSE також можливий за відсутності персонажа або старого протоколу.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Гілка togglefly викликає bridge.ToggleFly.

Негайно повертає Unit, не очікуючи на підтвердження режиму.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Через Invoke виконує надсилання на ігровому потоці.

Не привласнює новий прапор Flying локально.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Формує пакет 0xBF/0x0032.

Прийняття та новий статус визначає сервер; API не повертає підтвердження.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight нижче — повністю наведена функція BASIC: перевіряє вихідний режим, відправляє одну команду та чекає на стан обмежений час.


## Приклади

### Включити політ за необхідності та перевірити результат

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Пояснення параметрів і виконання:**

- Приклад призначений для свого Gargoyle на сервері, що підтримує політ. EnsureFlight(timeoutMs) повертає 1/TRUE, якщо спостерігається політ, інакше 0/FALSE. 2000 - межа очікування в мілісекундах; перевірки кожні 50 мс. Якщо вже летить, ToggleFly не викликається. Надсилається не більше одного запиту, потім перевіряється стан у відповідь. Пауза скрипта/затримка планувальника може збільшити реальний час.

### Запросити посадку лише під час польоту

```vb
SUB Main()
    # Не змінюємо режим, якщо політ вже вимкнено або персонаж відсутній.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- До 40 очікувань на 50 мс, тільки один запит. Перевірка Connected не дає прийняти вимкнення за успішну посадку. Пауза скрипта може збільшити час.

### Команда ручного перемикання для гарячої кнопки

```vb
SUB Main()
    # Усвідомлений toggle: стан змінюється у протилежний бік.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Призначте Main на клавішу одного запиту перемикання. Це не EnsureFlight: повторне натискання під час польоту запитує посадку. Повторні клавіші або два паралельні скрипти можуть надіслати кілька запитів; обмежувач тут не встановлюється.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
