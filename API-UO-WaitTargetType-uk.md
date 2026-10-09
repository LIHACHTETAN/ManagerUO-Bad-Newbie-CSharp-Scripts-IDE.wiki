# UO.WaitTargetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає предмет graphic/hue і ставить його в чергу наступної мети.

## Точний синтаксис

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

## Параметри

- `type` — Graphic/type Integer, hex-рядок або встановлений названий type. Це не предмет serial.
- `color` — Необов'язковий Integer hue; за замовчуванням -1 – будь-який колір.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitTargetType

Шукає предмет graphic/hue і ставить його в чергу наступної мети.

Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitTargetType`.

#### 2. FindType

Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21")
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
    # Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при
    # serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime
    # TicksTarget.

    # Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
    UO.WaitTargetType("0x0E21", -1)
End Sub
```

**Пояснення параметрів і виконання:**

- Область: рюкзак із рекурсивним пошуком. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Пояснення параметрів і виконання:**

- Немає предмета – повідомлення та CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет та не чекає на cursor.

---

[ru](API-UO-WaitTargetType) · [en](API-UO-WaitTargetType-en) · [uk](API-UO-WaitTargetType-uk) · [de](API-UO-WaitTargetType-de) · [fr](API-UO-WaitTargetType-fr) · [it](API-UO-WaitTargetType-it) · [es](API-UO-WaitTargetType-es) · [zh-tw](API-UO-WaitTargetType-zh-tw) · [ja](API-UO-WaitTargetType-ja) · [ko](API-UO-WaitTargetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
