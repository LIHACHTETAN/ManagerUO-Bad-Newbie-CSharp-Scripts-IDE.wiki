# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє всі текстові фільтри JournalManager.

## Точний синтаксис

```text
UO.ClearJournalIgnore() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Видалення фільтрів не видаляє історію та не скасовує фільтри імен AddChatUserIgnore.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє всі текстові фільтри JournalManager. У цій стадії викликаються `ClearJournalIgnore`. Видалення фільтрів не видаляє історію та не скасовує фільтри імен AddChatUserIgnore.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

Метод `ClearJournalIgnore` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

Метод `ClearYokoIgnoredText` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `ClearYokoIgnoredText`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Видаляє всі текстові фільтри JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляє всі текстові фільтри JournalManager.

    # Видаляє всі текстові фільтри JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляє всі текстові фільтри JournalManager.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Видаляє всі текстові фільтри JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Знову дозволити відображення тексту You see.

    # Знову дозволити відображення тексту You see.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Знову дозволити відображення тексту You see.

### Повторне очищення

```vb
# Повторне очищення
#
# Видаляє всі текстові фільтри JournalManager.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
