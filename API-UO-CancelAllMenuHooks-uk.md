# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі зареєстровані автоматичні hooks старі серверні меню клієнта.

## Точний синтаксис

```text
UO.CancelAllMenuHooks() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Викликає менеджера ClearMenuHooks. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього слугує CloseMenu.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі зареєстровані автоматичні hooks старі серверні меню клієнта. У цій стадії викликаються `ClearMenuHooks`. Викликає менеджера ClearMenuHooks. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього слугує CloseMenu.

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

Метод `ClearMenuHooks` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearMenuHooks`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Зняти все hooks

```vb
# Зняти все hooks
#
# Видаляє всі зареєстровані автоматичні hooks старі серверні меню клієнта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видалення відноситься до всього набору клієнта menu hooks.

    # Видалення відноситься до всього набору клієнта menu hooks.
    UO.CancelAllMenuHooks()
END SUB
```

**Пояснення параметрів і виконання:**

- Видалення відноситься до всього набору клієнта menu hooks.

### Обмежити дію AutoMenu

```vb
# Обмежити дію AutoMenu
#
# Видаляє всі зареєстровані автоматичні hooks старі серверні меню клієнта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

    # Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**Пояснення параметрів і виконання:**

- Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

### Зупинити автоматичний вибір та закрити меню

```vb
# Зупинити автоматичний вибір та закрити меню
#
# Видаляє всі зареєстровані автоматичні hooks старі серверні меню клієнта.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

    # Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Пояснення параметрів і виконання:**

- Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
