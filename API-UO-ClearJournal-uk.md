# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє рядки із загального локального журналу.

## Точний синтаксис

```text
UO.ClearJournal() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник збігів та вибір поточного скрипту скидаються.

## Поведінка

- Загальний буфер доступний усім скриптам: віддалені рядки перестають перебувати. Знімки, раніше збережені іншими скриптами, можуть залишитися, але їхній індекс стане -1.
- Без текстового фільтра очищується весь буфер Classic UO, включаючи System. Локальний файл журналу та повідомлення сервера не видаляються.
- Первинний довідник:  .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє рядки із загального локального журналу. Загальний буфер доступний усім скриптам: віддалені рядки перестають перебувати. Знімки, раніше збережені іншими скриптами, можуть залишитися, але їхній індекс стане -1. Без текстового фільтра очищується весь буфер Classic UO, включаючи System. Локальний файл журналу та повідомлення сервера не видаляються. Первинний довідник:  .

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

Метод `DeleteJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `DeleteJournal`.

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `DeleteJournal`.

#### 3. DeleteJournal

Метод `DeleteJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `DeleteJournal`.

#### 4. DeleteJournal

Метод `DeleteJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `DeleteJournal`.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `DeleteJournal`.

#### 5. DeleteJournal

Метод `DeleteJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DeleteJournal`.

#### 6. DeleteJournal

Метод `DeleteJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DeleteJournal`.

Підсумок зовнішньої команди: Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник збігів та вибір поточного скрипту скидаються.


## Приклади

### Очистити вибрану область журналу

```vb
# Очистити вибрану область журналу
#
# Видаляє рядки із загального локального журналу.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Аргументів немає. Видаляються всі рядки загального буфера.
    # Лічильник останнього пошуку стає 0; Print після очищення може додати новий рядок.

    # Аргументів немає. Видаляються всі рядки загального буфера.
    UO.ClearJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає. Видаляються всі рядки загального буфера.
- Лічильник останнього пошуку стає 0; Print після очищення може додати новий рядок.

### Очистити перед очікуванням

```vb
# Очистити перед очікуванням
#
# Видаляє рядки із загального локального журналу.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Очищення виконується до збереження тимчасової мітки. 1000 – обмежене очікування в
    # мілісекундах.
    # Для виключення старих повідомлень зазвичай достатньо мітки часу; очищення стосується і інших
    # скриптів.

    # Очищення виконується до збереження тимчасової мітки. 1000 – обмежене очікування в мілісекундах.
    UO.ClearJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Пояснення параметрів і виконання:**

- Очищення виконується до збереження тимчасової мітки. 1000 – обмежене очікування в мілісекундах.
- Для виключення старих повідомлень зазвичай достатньо мітки часу; очищення стосується і інших скриптів.

### Перевірити скидання вибраного запису

```vb
# Перевірити скидання вибраного запису
#
# Видаляє рядки із загального локального журналу.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
    # Змінна text зберігає раніше прочитану копію, а GetFoundedText вже очищено.

    # Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
    VAR text = UO.Journal(0)
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Пояснення параметрів і виконання:**

- Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
- Змінна text зберігає раніше прочитану копію, а GetFoundedText вже очищено.

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
