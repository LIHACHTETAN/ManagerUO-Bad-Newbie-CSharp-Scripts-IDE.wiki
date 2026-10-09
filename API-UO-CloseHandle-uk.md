# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує вихід поточної програми клієнта через Client.Game.Exit.

## Точний синтаксис

```text
UO.CloseHandle() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- CloseUO прямує до того ж bridge.CloseHandle. Exit виконується на ігровому потоці; якщо Client.Game відсутня, дія відсутня. Команда не є закриттям окремого gump.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. CloseHandle

Запитує вихід поточної програми клієнта через Client.Game.Exit. У цій стадії викликаються `CloseHandle`. CloseUO прямує до того ж bridge.CloseHandle. Exit виконується на ігровому потоці; якщо Client.Game відсутня, дія відсутня. Команда не є закриттям окремого gump.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CloseHandle`.

#### 2. CloseHandle

Метод `CloseHandle` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CloseHandle`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Завершити клієнт

```vb
# Завершити клієнт
#
# Запитує вихід поточної програми клієнта через Client.Game.Exit.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Виклик запитує про завершення програми клієнта.

    # Виклик запитує про завершення програми клієнта.
    UO.CloseHandle()
END SUB
```

**Пояснення параметрів і виконання:**

- Виклик запитує про завершення програми клієнта.

### Явна умова завершення

```vb
# Явна умова завершення
#
# Запитує вихід поточної програми клієнта через Client.Game.Exit.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.

    # Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.

### Процедура завершення

```vb
# Процедура завершення
#
# Запитує вихід поточної програми клієнта через Client.Game.Exit.
#
# Unit — значення, що повертається, немає.

SUB FinishClient(enabled)
    # Вихід відправляється лише за ненульового enabled.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # Цілком оголошений helper допускає явне включення виходу.

    FinishClient(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Цілком оголошений helper допускає явне включення виходу.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
