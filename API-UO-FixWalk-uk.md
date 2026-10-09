# UO.FixWalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібен ClassicUO.

## Точний синтаксис

```text
UO.FixWalk() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібен ClassicUO. Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

```csharp
case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Повідомлення про сумісність

```vb
# Повідомлення про сумісність
#
# Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Повідомлення описує відсутність потреби у старому патчі.

    # Повідомлення описує відсутність потреби у старому патчі.
    UO.FixWalk()
END SUB
```

**Пояснення параметрів і виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

### Виклик у процедурі

```vb
# Виклик у процедурі
#
# Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB CompatibilityNotice()
    # Сумісний дзвінок лише друкує повідомлення.
    UO.FixWalk()
END SUB

SUB Main()
    # Процедура сумісності не змінює світ ігор.

    CompatibilityNotice()
END SUB
```

**Пояснення параметрів і виконання:**

- Процедура сумісності не змінює світ ігор.

### Продовження скрипту

```vb
# Продовження скрипту
#
# Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Після діагностичного повідомлення виконання продовжується.

    # Після діагностичного повідомлення виконання продовжується.
    UO.FixWalk()
    UO.Print('continued')
END SUB
```

**Пояснення параметрів і виконання:**

- Після діагностичного повідомлення виконання продовжується.

---

[ru](API-UO-FixWalk) · [en](API-UO-FixWalk-en) · [uk](API-UO-FixWalk-uk) · [de](API-UO-FixWalk-de) · [fr](API-UO-FixWalk-fr) · [it](API-UO-FixWalk-it) · [es](API-UO-FixWalk-es) · [zh-tw](API-UO-FixWalk-zh-tw) · [ja](API-UO-FixWalk-ja) · [ko](API-UO-FixWalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
