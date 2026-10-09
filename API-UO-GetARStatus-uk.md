# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.

## Точний синтаксис

```text
UO.GetARStatus() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer 1 - автоматичний reconnect включений; 0 - вимкнено.

## Поведінка

- SessionControl.AutoReconnect має пріоритет. За відсутності SessionControl використовується Settings.GlobalSettings.Reconnect. Це налаштування, а не стан поточного з'єднання чи кількість спроб.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта. У цій стадії викликаються `GetAutoReconnect`. SessionControl.AutoReconnect має пріоритет. За відсутності SessionControl використовується Settings.GlobalSettings.Reconnect. Це налаштування, а не стан поточного з'єднання чи кількість спроб.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

Метод `GetAutoReconnect` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetAutoReconnect`.

Підсумок зовнішньої команди: Integer 1 - автоматичний reconnect включений; 0 - вимкнено.


## Приклади

### Прочитати налаштування

```vb
# Прочитати налаштування
#
# Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.
#
# Integer 1 - автоматичний reconnect включений; 0 - вимкнено.

SUB Main()
    # Читання не здійснює підключення.

    # Читання не здійснює підключення.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Пояснення параметрів і виконання:**

- Читання не здійснює підключення.

### Порівняти зі з'єднанням

```vb
# Порівняти зі з'єднанням
#
# Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.
#
# Integer 1 - автоматичний reconnect включений; 0 - вимкнено.

SUB Main()
    # Налаштування AR та фактичне з'єднання – два окремих значення.

    # Налаштування AR та фактичне з'єднання – два окремих значення.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Пояснення параметрів і виконання:**

- Налаштування AR та фактичне з'єднання – два окремих значення.

### Підключення вручну при вимкненому AR

```vb
# Підключення вручну при вимкненому AR
#
# Читає прапор автоматичного перепідключення поточної сесії менеджера або глобального клієнта.
#
# Integer 1 - автоматичний reconnect включений; 0 - вимкнено.

SUB Main()
    # Connect вручну допускається при вимкненому автоматичному reconnect.

    # Connect вручну допускається при вимкненому автоматичному reconnect.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Connect вручну допускається при вимкненому автоматичному reconnect.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
