# UO.TicksSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає збережену позначку TicksSkill.

## Точний синтаксис

```text
UO.TicksSkill() -> Integer
```

## Параметри

Параметрів немає.

## Повертає

Integer - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

## Поведінка

- Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це автоматичне спостереження всіх ручних/серверних дій. Сама команда позначку не змінює.
- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. TicksSkill

Читає збережену позначку TicksSkill.

Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це автоматичне спостереження всіх ручних/серверних дій. Сама команда позначку не змінює.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `TicksSkill`.

#### 2. Timer

Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це автоматичне спостереження всіх ручних/серверних дій. Сама команда позначку не змінює.

Integer - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Timer`.

UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає збережену позначку TicksSkill.
#
# Integer - позначка UO.Timer в десятих частках секунди від старту runtime. 0 — позначка ще не
# встановлена або подія була в першу десяту секунди; це не мілісекунди і не календарне
# час.

Sub Main()
    # Читає збережену позначку TicksSkill.

    # Читає збережену позначку TicksSkill.
    Dim stamp = UO.TicksSkill()
    UO.Print(stamp)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає збережену позначку TicksSkill.

### Явний варіант

```vb
# Явний варіант
#
# Читає збережену позначку TicksSkill.
#
# Integer - позначка UO.Timer в десятих частках секунди від старту runtime. 0 — позначка ще не
# встановлена або подія була в першу десяту секунди; це не мілісекунди і не календарне
# час.

Sub Main()
    # Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це не
    # автоматичне спостереження всіх ручних/серверних процесів. Сама команда позначку не змінює.

    # Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це автоматичне спостереження всіх ручних/серверних дій. Сама команда позначку не змінює.
    Dim stamp = UO.TicksSkill()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Пояснення параметрів і виконання:**

- Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це автоматичне спостереження всіх ручних/серверних дій. Сама команда позначку не змінює.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає збережену позначку TicksSkill.
#
# Integer - позначка UO.Timer в десятих частках секунди від старту runtime. 0 — позначка ще не
# встановлена або подія була в першу десяту секунди; це не мілісекунди і не календарне
# час.

Sub Main()
    # UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не
    # порівнюються.

    # UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.
    Dim before = UO.TicksSkill()
    UO.Wait(250)
    Dim after = UO.TicksSkill()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-TicksSkill) · [en](API-UO-TicksSkill-en) · [uk](API-UO-TicksSkill-uk) · [de](API-UO-TicksSkill-de) · [fr](API-UO-TicksSkill-fr) · [it](API-UO-TicksSkill-it) · [es](API-UO-TicksSkill-es) · [zh-tw](API-UO-TicksSkill-zh-tw) · [ja](API-UO-TicksSkill-ja) · [ko](API-UO-TicksSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
