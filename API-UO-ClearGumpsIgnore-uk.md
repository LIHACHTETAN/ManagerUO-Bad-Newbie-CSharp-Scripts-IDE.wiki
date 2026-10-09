# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає обидва набори ігнорованих gump ID і gump serial runtime.

## Точний синтаксис

```text
UO.ClearGumpsIgnore() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Чи не закриває вікна. Після очищення GetGumpInfo знову може повернути знімок раніше ігнорованого gump.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Очищає обидва набори ігнорованих gump ID і gump serial runtime. Читається чи змінюється стан `IgnoredGumpIds`, `IgnoredGumpSerials`. Чи не закриває вікна. Після очищення GetGumpInfo знову може повернути знімок раніше ігнорованого gump.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Очищає обидва набори ігнорованих gump ID і gump serial runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очищає обидва набори ігнорованих gump ID і gump serial runtime.

    # Очищає обидва набори ігнорованих gump ID і gump serial runtime.
    UO.ClearGumpsIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Очищає обидва набори ігнорованих gump ID і gump serial runtime.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Очищає обидва набори ігнорованих gump ID і gump serial runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Зняти додане правило ігнорування.

    # Зняти додане правило ігнорування.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Зняти додане правило ігнорування.

### Повторне очищення

```vb
# Повторне очищення
#
# Очищає обидва набори ігнорованих gump ID і gump serial runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
