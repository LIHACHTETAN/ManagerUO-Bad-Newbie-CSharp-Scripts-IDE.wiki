# UO.BoxHack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібен ClassicUO.

## Точний синтаксис

```text
UO.BoxHack() -> Unit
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

Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібен ClassicUO. Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

```csharp
case "boxhack":
                case "fixtalk":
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
# Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Повідомлення описує відсутність потреби у старому патчі.

    # Повідомлення описує відсутність потреби у старому патчі.
    UO.BoxHack()
END SUB
```

**Пояснення параметрів і виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

### Виклик у процедурі

```vb
# Виклик у процедурі
#
# Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB CompatibilityNotice()
    # Сумісний дзвінок лише друкує повідомлення.
    UO.BoxHack()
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
# Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібен ClassicUO.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Після діагностичного повідомлення виконання продовжується.

    # Після діагностичного повідомлення виконання продовжується.
    UO.BoxHack()
    UO.Print('continued')
END SUB
```

**Пояснення параметрів і виконання:**

- Після діагностичного повідомлення виконання продовжується.

---

[ru](API-UO-BoxHack) · [en](API-UO-BoxHack-en) · [uk](API-UO-BoxHack-uk) · [de](API-UO-BoxHack-de) · [fr](API-UO-BoxHack-fr) · [it](API-UO-BoxHack-it) · [es](API-UO-BoxHack-es) · [zh-tw](API-UO-BoxHack-zh-tw) · [ja](API-UO-BoxHack-ja) · [ko](API-UO-BoxHack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
