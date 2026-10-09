# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надсилає дію персонажа bow через GameActions.EmoteAction.

## Точний синтаксис

```text
UO.Bow() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Це анімація/дія персонажа. Команда не повертає підтвердження сервера і не чекає на закінчення анімації.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Надсилає дію персонажа bow через GameActions.EmoteAction. У цій стадії викликаються `Bow`. Це анімація/дія персонажа. Команда не повертає підтвердження сервера і не чекає на закінчення анімації.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Bow

Метод `Bow` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Bow`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Уклін

```vb
# Уклін
#
# Надсилає дію персонажа bow через GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Надіслати один уклін.

    # Надіслати один уклін.
    UO.Bow()
END SUB
```

**Пояснення параметрів і виконання:**

- Надіслати один уклін.

### Уклін при з'єднанні

```vb
# Уклін при з'єднанні
#
# Надсилає дію персонажа bow через GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перевірка з'єднання передує надсилання дії.

    # Перевірка з'єднання передує надсилання дії.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перевірка з'єднання передує надсилання дії.

### Процедура привітання

```vb
# Процедура привітання
#
# Надсилає дію персонажа bow через GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Greet()
    # Відправляє один уклін без очікування на анімацію.
    UO.Bow()
END SUB

SUB Main()
    # Повністю оголошена процедура відправляє ту ж дію.

    Greet()
END SUB
```

**Пояснення параметрів і виконання:**

- Повністю оголошена процедура відправляє ту ж дію.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
