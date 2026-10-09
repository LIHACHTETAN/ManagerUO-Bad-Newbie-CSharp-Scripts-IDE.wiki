# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє надходження свіжої відповіді сервера за відведений час, наприклад перед продовженням скрипту після затримки мережі.

## Точний синтаксис

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Параметри

- `timeout` — timeout / timeoutMS — очікування однієї спроби в мілісекундах, перетворене на Integer з мінімумом 0. Нуль може надіслати запит, але не чекає; це не нескінченний тайм-аут.
- `timeoutMS` — timeout / timeoutMS — очікування однієї спроби в мілісекундах, перетворене на Integer з мінімумом 0. Нуль може надіслати запит, але не чекає; це не нескінченний тайм-аут.
- `retries` — retries — ЗАГАЛЬНА кількість спроб, не додаткові повтори. Integer з мінімумом 1. (250, 3) — до трьох спроб по 250 мс, до першого успіху.

## Повертає

Integer Boolean: 1 = TRUE — свіжа відповідь; 0 = FALSE — запит неможливий або строк минув. Однопараметрична форма Any фактично повертає цей Integer, а не пінг чи кількість спроб.

## Поведінка

- CheckLag() — одна спроба до 10000 мс. CheckLag(timeoutMS) — одна спроба із заданим очікуванням. CheckLag(timeout, retries) повторює до успіху або вичерпання спроб.
- Очікування затримує скрипт і не підтверджує ігрову дію. Перепідключення й зміни мережевих налаштувань немає. Сервер може ігнорувати echo; невдача не доводить розрив зв’язку. Час залежить також від планувальника. Не перевіряйте кожен кадр; зупинка скрипту перериває очікування.
- [UO.GetPing](API-UO-GetPing-uk) · [UO.CheckLag](API-UO-CheckLag-uk) · [UO.IsOnline](API-UO-IsOnline-uk)

### Внутрішні функції: від виклику до результату

Перевіряє надходження свіжої відповіді сервера за відведений час, наприклад перед продовженням скрипту після затримки мережі.

#### 1. CheckLag

timeout, retries

CheckLag() — одна спроба до 10000 мс. CheckLag(timeoutMS) — одна спроба із заданим очікуванням. CheckLag(timeout, retries) повторює до успіху або вичерпання спроб.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing перевіряє світ і зв’язок в ігровому потоці, надсилає токен через SendPingProbe та чекає зміни покоління відповіді токена, викликаючи Wait до 10 мс. PingReceived оновлює ServerPing. Після тайм-ауту старий успішний результат не підставляється.

Код проєкту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing перевіряє світ і зв’язок в ігровому потоці, надсилає токен через SendPingProbe та чекає зміни покоління відповіді токена, викликаючи Wait до 10 мс. PingReceived оновлює ServerPing. Після тайм-ауту старий успішний результат не підставляється.

Код проєкту: `src/ClassicUO.Client/Network/NetStatistics.cs`; функція `PingReceived`.

Очікування затримує скрипт і не підтверджує ігрову дію. Перепідключення й зміни мережевих налаштувань немає. Сервер може ігнорувати echo; невдача не доводить розрив зв’язку. Час залежить також від планувальника. Не перевіряйте кожен кадр; зупинка скрипту перериває очікування.


## Приклади

### CheckLag — 1

```vb
# CheckLag — 1
#
# Перевіряє надходження свіжої відповіді сервера за відведений час, наприклад перед продовженням
# скрипту після затримки мережі.
#
# Integer Boolean: 1 = TRUE — свіжа відповідь; 0 = FALSE — запит неможливий або строк минув.
# Однопараметрична форма Any фактично повертає цей Integer, а не пінг чи кількість спроб.

SUB Main()
    # Без параметрів очікування до 10 секунд. TRUE — свіжа echo-відповідь. Окремий Hiding може бути
    # відхилений ігровими правилами.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Без параметрів очікування до 10 секунд. TRUE — свіжа echo-відповідь. Окремий Hiding може бути відхилений ігровими правилами.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Перевіряє надходження свіжої відповіді сервера за відведений час, наприклад перед продовженням
# скрипту після затримки мережі.
#
# Integer Boolean: 1 = TRUE — свіжа відповідь; 0 = FALSE — запит неможливий або строк минув.
# Однопараметрична форма Any фактично повертає цей Integer, а не пінг чи кількість спроб.

SUB Main()
    # 250 — очікування спроби, 3 — усього спроб. Успіх зупиняє повтори; 0 не дозволяє продовжити
    # дію. Це не пінг 250 мс і не три додаткові повтори.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Пояснення параметрів і виконання:**

- 250 — очікування спроби, 3 — усього спроб. Успіх зупиняє повтори; 0 не дозволяє продовжити дію. Це не пінг 250 мс і не три додаткові повтори.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Перевіряє надходження свіжої відповіді сервера за відведений час, наприклад перед продовженням
# скрипту після затримки мережі.
#
# Integer Boolean: 1 = TRUE — свіжа відповідь; 0 = FALSE — запит неможливий або строк минув.
# Однопараметрична форма Any фактично повертає цей Integer, а не пінг чи кількість спроб.

SUB Main()
    # CanContinue(timeoutMs, attempts) перевіряє UO.IsOnline та свіжу відповідь. Тут FALSE = 0. 500
    # мс і дві спроби — окремі параметри; автоматичне перепідключення не запускається.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Пояснення параметрів і виконання:**

- CanContinue(timeoutMs, attempts) перевіряє UO.IsOnline та свіжу відповідь. Тут FALSE = 0. 500 мс і дві спроби — окремі параметри; автоматичне перепідключення не запускається.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
