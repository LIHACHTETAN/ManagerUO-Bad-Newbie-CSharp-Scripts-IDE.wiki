# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає чотири поля поточної конфігурації клієнта з'єднання.

## Точний синтаксис

```text
UO.ExtendedInfo() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Поведінка

- Порядок полів фіксовано. ClientPath та CurrentProfilePath - клієнтські шляхи. GameServerAddress та GameServerPort читають глобальні Settings.GlobalSettings.IP/Port: це налаштована адреса, не перевірка фактичного peer менеджерської сесії. Список не містить пароля і не запитує відомості сервера. Порожні значення можливі до вибору профілю/з'єднання.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Повертає чотири поля поточної конфігурації клієнта з'єднання. Порядок полів фіксовано. ClientPath та CurrentProfilePath - клієнтські шляхи. GameServerAddress та GameServerPort читають глобальні Settings.GlobalSettings.IP/Port: це налаштована адреса, не перевірка фактичного peer менеджерської сесії. Список не містить пароля і не запитує відомості сервера. Порожні значення можливі до вибору профілю/з'єднання.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Підсумок зовнішньої команди: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Приклади

### Вивести поля

```vb
# Вивести поля
#
# Повертає чотири поля поточної конфігурації клієнта з'єднання.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Масив містить змішані типи, тому використовується CStr.

    # Масив містить змішані типи, тому використовується CStr.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Пояснення параметрів і виконання:**

- Масив містить змішані типи, тому використовується CStr.

### Вивести адресу та порт

```vb
# Вивести адресу та порт
#
# Повертає чотири поля поточної конфігурації клієнта з'єднання.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Індекси 2 та 3 — адреса та порт.

    # Індекси 2 та 3 — адреса та порт.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Пояснення параметрів і виконання:**

- Індекси 2 та 3 — адреса та порт.

### Прочитати шлях профілю

```vb
# Прочитати шлях профілю
#
# Повертає чотири поля поточної конфігурації клієнта з'єднання.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Індекс 1 - CurrentProfilePath, а не ClientPath.

    # Індекс 1 - CurrentProfilePath, а не ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Пояснення параметрів і виконання:**

- Індекс 1 - CurrentProfilePath, а не ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
