# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.

## Точний синтаксис

```text
UO.TicksTarget() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime. До першої такої підготовки – 0. Це позначка, не тривалість очікування, не мілісекунди та не ID мети.

## Поведінка

- Безпосередні TargetToObject/TargetToTile/TargetToXYZ не готують чергу і цю позначку не оновлюють.
- Деякі команди пошуку відповідають безпосередньо через bridge; TicksTarget не є універсальним часом будь-якої зміни target.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. TicksTarget

Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.

Зареєстровані форми:
```text
UO.TicksTarget() -> Integer
```

Безпосередні TargetToObject/TargetToTile/TargetToXYZ не готують чергу і цю позначку не оновлюють.

Перевірений фрагмент C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `TicksTarget`.

Integer - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime. До першої такої підготовки – 0. Це позначка, не тривалість очікування, не мілісекунди та не ID мети.


## Приклади

### Запам'ятати момент підготовки

```vb
# Запам'ятати момент підготовки
#
# Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх
# викликають оболонки.
#
# Integer - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime.
# До першої такої підготовки – 0. Це позначка, не тривалість очікування, не мілісекунди та не ID
# цілі.

SUB Main()
    # Аргументів немає; WaitTargetSelf оновлює позначку.
    # stamp вимірюється десятими частками секунди.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає; WaitTargetSelf оновлює позначку.
- stamp вимірюється десятими частками секунди.

### Обчислити минулий час

```vb
# Обчислити минулий час
#
# Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх
# викликають оболонки.
#
# Integer - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime.
# До першої такої підготовки – 0. Це позначка, не тривалість очікування, не мілісекунди та не ID
# цілі.

SUB Main()
    # WAIT=250 мілісекунд.
    # Через дискретність позначки elapsed зазвичай 2 або 3, а не 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Пояснення параметрів і виконання:**

- WAIT=250 мілісекунд.
- Через дискретність позначки elapsed зазвичай 2 або 3, а не 250.

### Переконайтеся в однаковому часі для числового serial

```vb
# Переконайтеся в однаковому часі для числового serial
#
# Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх
# викликають оболонки.
#
# Integer - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime.
# До першої такої підготовки – 0. Це позначка, не тривалість очікування, не мілісекунди та не ID
# цілі.

SUB Main()
    # selfId - Integer serial свого персонажа.
    # Числова форма оновлює позначку як рядкова; параметрів TicksTarget немає.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Пояснення параметрів і виконання:**

- selfId - Integer serial свого персонажа.
- Числова форма оновлює позначку як рядкова; параметрів TicksTarget немає.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
