# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє рядки з назвою автора System.

## Точний синтаксис

```text
UO.ClearSystemJournal() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник збігів та вибір поточного скрипту скидаються.

## Поведінка

- Загальний буфер доступний усім скриптам: віддалені рядки перестають перебувати. Знімки, раніше збережені іншими скриптами, можуть залишитися, але їхній індекс стане -1.
- System розпізнається на ім'я автора без урахування регістру; це фільтр загального журналу ClassicUO.
- Первинний довідник:  .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Видаляє рядки з назвою автора System. У цій стадії викликаються `DeleteSystemJournal`. Загальний буфер доступний усім скриптам: віддалені рядки перестають перебувати. Знімки, раніше збережені іншими скриптами, можуть залишитися, але їхній індекс стане -1. System розпізнається на ім'я автора без урахування регістру; це фільтр загального журналу ClassicUO. Первинний довідник:  .

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

Метод `SelectJournalEntry` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SelectJournalEntry`.

#### 3. DeleteSystemJournal

Метод `DeleteSystemJournal` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `DeleteSystemJournal`.

Підсумок зовнішньої команди: Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник збігів та вибір поточного скрипту скидаються.


## Приклади

### Очистити вибрану область журналу

```vb
# Очистити вибрану область журналу
#
# Видаляє рядки з назвою автора System.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Аргументів немає. Видаляються лише рядки System.
    # Лічильник останнього пошуку стає 0; Print після очищення може додати новий рядок.

    # Аргументів немає. Видаляються лише рядки System.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає. Видаляються лише рядки System.
- Лічильник останнього пошуку стає 0; Print після очищення може додати новий рядок.

### Очистити перед очікуванням

```vb
# Очистити перед очікуванням
#
# Видаляє рядки з назвою автора System.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Очищення виконується до збереження тимчасової мітки. 1000 – обмежене очікування в
    # мілісекундах.
    # Для виключення старих повідомлень зазвичай достатньо мітки часу; очищення стосується і інших
    # скриптів.

    # Очищення виконується до збереження тимчасової мітки. 1000 – обмежене очікування в мілісекундах.
    UO.ClearSystemJournal()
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
# Видаляє рядки з назвою автора System.
#
# Unit - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник
# збігів та вибір поточного скрипту скидаються.

SUB Main()
    # Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
    # Змінна text зберігає раніше прочитану копію, а GetFoundedText вже очищено.

    # Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Пояснення параметрів і виконання:**

- Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
- Змінна text зберігає раніше прочитану копію, а GetFoundedText вже очищено.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
