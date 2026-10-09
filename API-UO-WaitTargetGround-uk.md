# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає предмет graphic/hue і ставить його в чергу наступної мети.

## Точний синтаксис

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Параметри

- `type` — Graphic/type Integer, hex-рядок або встановлений названий type. Це не предмет serial.
- `color` — Необов'язковий Integer hue; за замовчуванням -1 – будь-який колір.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitTargetGround

Шукає предмет graphic/hue і ставить його в чергу наступної мети.

Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetGround`.

#### 2. FindType

Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `FindType`.

#### 3. WaitTargetObject

Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetObject`.

Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Шукає предмет graphic/hue і ставить його в чергу наступної мети.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Шукає предмет graphic/hue і ставить його в чергу наступної мети.

    # Шукає предмет graphic/hue і ставить його в чергу наступної мети.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Пояснення параметрів і виконання:**

- Шукає предмет graphic/hue і ставить його в чергу наступної мети.

### Явний варіант

```vb
# Явний варіант
#
# Шукає предмет graphic/hue і ставить його в чергу наступної мети.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає
    # знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи прямо не
    # оновлюють runtime TicksTarget.

    # Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Пояснення параметрів і виконання:**

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Шукає предмет graphic/hue і ставить його в чергу наступної мети.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems;
    # команда не використовує знайдений предмет та не чекає на cursor.

    # Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Пояснення параметрів і виконання:**

- Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
