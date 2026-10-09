# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає локальний фільтр для записів ігрового журналу ClassicUO.

## Точний синтаксис

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Параметри

- `Str` — непустий фрагмент тексту для пошуку в тексті запису журналу.

## Повертає

`Unit`. Команда не повертає кількість збігів.

## Поведінка

- Текст обрізається з обох боків; порожній рядок не додається. Під час перевірки запису пошук підрядка виконується без урахування регістру. Збіг записується локально в журналі клієнта; сервер не одержує фільтр. `UO.ClearJournalIgnore()` очищає всі додані текстові фільтри. Вже відображені записи не відновлюються під час очищення.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає локальний текстовий фільтр для записів журналу ClassicUO. У цій стадії викликаються `AddJournalIgnore`. Текст обрізається з обох боків; порожній рядок не додається. Під час перевірки запису пошук підрядка виконується без урахування регістру. Збіг записується локально в журналі клієнта; сервер не одержує фільтр. `UO.ClearJournalIgnore()` очищає всі додані текстові фільтри. Вже відображені записи не відновлюються під час очищення.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

Метод `AddJournalIgnore` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

Метод `AddYokoIgnoredText` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `AddYokoIgnoredText`.

#### 4. ShouldDisplay

Метод `ShouldDisplay` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `ShouldDisplay`.

Підсумок зовнішньої команди `Unit`. Команда не повертає кількість збігів.


## Приклади

### Приховувати нові записи, які містять фразу.

```vb
# Приховувати нові записи, які містять фразу.
#
# Додає локальний фільтр для записів ігрового журналу ClassicUO.
#
# `Unit`. Команда не повертає кількість збігів.

SUB Main()
    # Приховувати нові записи, які містять фразу.

    # Приховувати нові записи, які містять фразу.
    UO.AddJournalIgnore('You see')
END SUB
```

**Пояснення параметрів і виконання:**

- Приховувати нові записи, які містять фразу.

### Фільтр шукає підрядок без урахування регістру.

```vb
# Фільтр шукає підрядок без урахування регістру.
#
# Додає локальний фільтр для записів ігрового журналу ClassicUO.
#
# `Unit`. Команда не повертає кількість збігів.

SUB Main()
    # Фільтр шукає підрядок без урахування регістру.

    # Фільтр шукає підрядок без урахування регістру.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Пояснення параметрів і виконання:**

- Фільтр шукає підрядок без урахування регістру.

### Кілька дзвінків додають незалежні текстові фільтри.

```vb
# Кілька дзвінків додають незалежні текстові фільтри.
#
# Додає локальний фільтр для записів ігрового журналу ClassicUO.
#
# `Unit`. Команда не повертає кількість збігів.

SUB Main()
    # Кілька дзвінків додають незалежні текстові фільтри.

    # Кілька дзвінків додають незалежні текстові фільтри.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Пояснення параметрів і виконання:**

- Кілька дзвінків додають незалежні текстові фільтри.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
