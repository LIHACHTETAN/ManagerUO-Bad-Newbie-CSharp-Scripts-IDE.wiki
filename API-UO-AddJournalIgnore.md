# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.

## Точный синтаксис

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Параметры

- `Str` — непустой текстовый фрагмент для поиска в тексте записи журнала.

## Возвращает

`Unit`. Команда не возвращает число совпадений.

## Поведение

- Текст обрезается по краям; пустая строка не добавляется. При проверке записи поиск подстроки выполняется без учёта регистра. Совпавшая запись скрывается локально в журнале клиента; сервер не получает фильтр. `UO.ClearJournalIgnore()` очищает все добавленные текстовые фильтры. Уже отображённые записи не восстанавливаются при очистке.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO. В этой стадии вызываются `AddJournalIgnore`. Текст обрезается по краям; пустая строка не добавляется. При проверке записи поиск подстроки выполняется без учёта регистра. Совпавшая запись скрывается локально в журнале клиента; сервер не получает фильтр. `UO.ClearJournalIgnore()` очищает все добавленные текстовые фильтры. Уже отображённые записи не восстанавливаются при очистке.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

Метод `AddJournalIgnore` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

Метод `AddYokoIgnoredText` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `AddYokoIgnoredText`.

#### 4. ShouldDisplay

Метод `ShouldDisplay` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функция `ShouldDisplay`.

Итог внешней команды: `Unit`. Команда не возвращает число совпадений.


## Примеры

### Скрывать новые записи, содержащие эту фразу.

```vb
# Скрывать новые записи, содержащие эту фразу.
#
# Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.
#
# `Unit`. Команда не возвращает число совпадений.

SUB Main()
    # Скрывать новые записи, содержащие эту фразу.

    # Скрывать новые записи, содержащие эту фразу.
    UO.AddJournalIgnore('You see')
END SUB
```

**Разбор параметров и выполнения:**

- Скрывать новые записи, содержащие эту фразу.

### Фильтр ищет подстроку без учёта регистра.

```vb
# Фильтр ищет подстроку без учёта регистра.
#
# Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.
#
# `Unit`. Команда не возвращает число совпадений.

SUB Main()
    # Фильтр ищет подстроку без учёта регистра.

    # Фильтр ищет подстроку без учёта регистра.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Разбор параметров и выполнения:**

- Фильтр ищет подстроку без учёта регистра.

### Несколько вызовов добавляют независимые текстовые фильтры.

```vb
# Несколько вызовов добавляют независимые текстовые фильтры.
#
# Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.
#
# `Unit`. Команда не возвращает число совпадений.

SUB Main()
    # Несколько вызовов добавляют независимые текстовые фильтры.

    # Несколько вызовов добавляют независимые текстовые фильтры.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Разбор параметров и выполнения:**

- Несколько вызовов добавляют независимые текстовые фильтры.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
