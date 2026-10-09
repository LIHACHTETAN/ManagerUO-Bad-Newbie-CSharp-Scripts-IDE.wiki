# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.

## Точний синтаксис

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Параметри

- `index` — Для форми (index,text): поточний індекс від 0, де 0 - новий рядок. Для форми (index): кількість старих рядків, що пропускаються від початку внутрішнього буфера, не індекс Journal; 0 знімає обмеження. Негативна одноаргументна межа обмежується 0.
- `StringIndex` — Ім'я index у сумісній двоаргументній реєстрації: поточний індекс Journal від 0.
- `text` — Новий текст існуючого рядка, включаючи пустий рядок. Обов'язковий у вигляді заміни тексту.
- `Text` — Те саме значення text у сумісній реєстрації.

## Повертає

Unit - немає значення, що повертається. За неправильного індексу двоаргументна форма нічого не змінює. Одноаргументна форма не змінює тексту.

## Поведінка

- Заміна локальна, сервер нічого не відправляється. Поля автора/часу зберігаються. Вже вибраний знімок тексту залишається незмінним до повторного Journal або пошуку.
- Одноаргументна межа - застаріле розширення: кількість старих рядків у поточному буфері; при витісненні/видаленні записів його зміст зсувається. Для надійної межі між діями використовуйте InJournalBetweenTimes із Now().
- Первинний довідник двоаргументної форми:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetJournalLine

Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.

Зареєстровані форми:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

Заміна локальна, сервер нічого не відправляється. Поля автора/часу зберігаються. Вже вибраний знімок тексту залишається незмінним до повторного Journal або пошуку.

Перевірений фрагмент C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetJournalLine`.

#### 2. SetJournalLine

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Одноаргументна межа - застаріле розширення: кількість старих рядків у поточному буфері; при витісненні/видаленні записів його зміст зсувається. Для надійної межі між діями використовуйте InJournalBetweenTimes із Now().

Перевірений фрагмент C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник двоаргументної форми:  .

Перевірений фрагмент C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник двоаргументної форми:  .

Перевірений фрагмент C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetJournalLine`.

#### 5. SetJournalLine

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник двоаргументної форми:  .

Перевірений фрагмент C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetJournalLine`.

Unit - немає значення, що повертається. За неправильного індексу двоаргументна форма нічого не змінює. Одноаргументна форма не змінює тексту.


## Приклади

### Позначити останній рядок

```vb
# Позначити останній рядок
#
# Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.
#
# Unit - немає значення, що повертається. При неправильному індексі двоаргументна форма нічого не
# змінює. Одноаргументна форма не змінює тексту.

SUB Main()
    # 0 - новий рядок; другий аргумент - її новий повний текст.
    # Це змінює локальний буфер. Між читанням та записом можуть надходити нові повідомлення; індекс не
    # є постійним ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - новий рядок; другий аргумент - її новий повний текст.
- Це змінює локальний буфер. Між читанням та записом можуть надходити нові повідомлення; індекс не є постійним ID.

### Замінити текст порожнім рядком

```vb
# Замінити текст порожнім рядком
#
# Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.
#
# Unit - немає значення, що повертається. При неправильному індексі двоаргументна форма нічого не
# змінює. Одноаргументна форма не змінює тексту.

SUB Main()
    # Порожній рядок замінює текст, але не видаляє запис та його автора.
    # Неправильний індекс пропускається. exists може бути TRUE навіть за text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній рядок замінює текст, але не видаляє запис та його автора.
- Неправильний індекс пропускається. exists може бути TRUE навіть за text="".

### Зняти обмеження пошуку

```vb
# Зняти обмеження пошуку
#
# Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.
#
# Unit - немає значення, що повертається. При неправильному індексі двоаргументна форма нічого не
# змінює. Одноаргументна форма не змінює тексту.

SUB Main()
    # Один аргумент 0 означає не пропускати старі рядки; це інша форма команди.
    # Пошук без обмеження та без урахування регістру. Жодний текст цією формою не замінюється.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Пояснення параметрів і виконання:**

- Один аргумент 0 означає не пропускати старі рядки; це інша форма команди.
- Пошук без обмеження та без урахування регістру. Жодний текст цією формою не замінюється.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
