# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює межу історії журналів клієнта, що зберігається.

## Точний синтаксис

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Параметри

- `newLength` — Число записів, що перетворюється на Integer. Runtime обмежує знизу до 1; JournalManager обмежує зверху Constants.MAX_JOURNAL_HISTORY_COUNT.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Зберігає state.JournalLength, а потім викликає SetJournalLength. JournalManager зменшує існуючу історію, видаляючи найстаріші записи до нового ліміту. Відфільтровані записи та відображення журналу – окремі механізми.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Змінює межу історії журналів клієнта, що зберігається. У цій стадії викликаються `SetJournalLength`. Читається чи змінюється стан `JournalLength`. Зберігає state.JournalLength, потім викликає SetJournalLength. JournalManager зменшує існуючу історію, видаляючи найстаріші записи до нового ліміту. Відфільтровані записи та відображення журналу – окремі механізми.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

Метод `SetJournalLength` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `SetJournalLength`.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetJournalLength`.

#### 3. SetYokoHistoryLimit

Метод `SetYokoHistoryLimit` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; функція `SetYokoHistoryLimit`.

#### 4. SetJournalLength

Метод `SetJournalLength` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функція `SetJournalLength`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Історія на 100 записів

```vb
# Історія на 100 записів
#
# Змінює межу історії журналів клієнта, що зберігається.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нова межа обмежує кількість записів, що зберігаються.

    # Нова межа обмежує кількість записів, що зберігаються.
    UO.ChangeJournalLength(100)
END SUB
```

**Пояснення параметрів і виконання:**

- Нова межа обмежує кількість записів, що зберігаються.

### Мінімальна історія

```vb
# Мінімальна історія
#
# Змінює межу історії журналів клієнта, що зберігається.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # При зменшенні ліміту старі записи видаляються.

    # При зменшенні ліміту старі записи видаляються.
    UO.ChangeJournalLength(1)
END SUB
```

**Пояснення параметрів і виконання:**

- При зменшенні ліміту старі записи видаляються.

### Нульове введення

```vb
# Нульове введення
#
# Змінює межу історії журналів клієнта, що зберігається.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нуль нормалізується в 1, а чи не очищає журнал.

    # Нуль нормалізується в 1, а чи не очищає журнал.
    UO.ChangeJournalLength(0)
END SUB
```

**Пояснення параметрів і виконання:**

- Нуль нормалізується в 1, а чи не очищає журнал.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
