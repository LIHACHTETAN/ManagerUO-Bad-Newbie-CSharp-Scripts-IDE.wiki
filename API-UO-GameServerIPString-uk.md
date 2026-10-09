# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає настроєну адресу сервера із глобальних налаштувань клієнта.

## Точний синтаксис

```text
UO.GameServerIPString() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.

## Поведінка

- GameServerAddress у поточному bridge читає глобальне налаштування IP. Це не DNS/мережний запит і не перевірка адреси фактичної peer; менеджерська сесія може мати власні параметри з'єднання.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає настроєну адресу сервера із глобальних налаштувань клієнта. GameServerAddress у поточному bridge читає глобальне налаштування IP. Це не DNS/мережний запит і не перевірка адреси фактичної peer; менеджерська сесія може мати власні параметри з'єднання.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди: String - Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.


## Приклади

### Прочитати адресу

```vb
# Прочитати адресу
#
# Читає настроєну адресу сервера із глобальних налаштувань клієнта.
#
# String - Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.

SUB Main()
    # Повертається поточне глобальне налаштування IP.

    # Повертається поточне глобальне налаштування IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Пояснення параметрів і виконання:**

- Повертається поточне глобальне налаштування IP.

### Перевірити порожню адресу

```vb
# Перевірити порожню адресу
#
# Читає настроєну адресу сервера із глобальних налаштувань клієнта.
#
# String - Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.

SUB Main()
    # Порожнє значення означає відсутність налаштування, а не виміряну мережну відмову.

    # Порожнє значення означає відсутність налаштування, а не виміряну мережну відмову.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожнє значення означає відсутність налаштування, а не виміряну мережну відмову.

### Зберегти знімок

```vb
# Зберегти знімок
#
# Читає настроєну адресу сервера із глобальних налаштувань клієнта.
#
# String - Settings.GlobalSettings.IP або порожній рядок, якщо значення відсутнє.

SUB Main()
    # Змінна зберігає рядок, отриманий першим дзвінком.

    # Змінна зберігає рядок, отриманий першим дзвінком.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Пояснення параметрів і виконання:**

- Змінна зберігає рядок, отриманий першим дзвінком.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
