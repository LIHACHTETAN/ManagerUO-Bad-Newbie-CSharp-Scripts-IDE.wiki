# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.

## Точний синтаксис

```text
UO.ClearChatUserIgnore() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Видалення фільтрів не видаляє записи історії та не скасовує текстові фільтри AddJournalIgnore.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі реєстронезалежні фільтри імен відправників JournalManager. У цій стадії викликаються `ClearChatUserIgnore`. Видалення фільтрів не видаляє записи історії та не скасовує текстові фільтри AddJournalIgnore.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

Метод `ClearChatUserIgnore` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

Метод `ClearYokoIgnoredUsers` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `ClearYokoIgnoredUsers`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.

    # Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Знову дозволити відображення повідомлень від імені Vendor.

    # Знову дозволити відображення повідомлень від імені Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Знову дозволити відображення повідомлень від імені Vendor.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
