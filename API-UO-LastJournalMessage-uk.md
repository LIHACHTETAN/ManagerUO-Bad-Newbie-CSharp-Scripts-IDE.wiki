# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає текст нового запису локального журналу.

## Точний синтаксис

```text
UO.LastJournalMessage() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить пустий текст.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Оновлює вибір поля Line* так само, як Journal(0).
- Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає текст нового запису локального журналу.

Зареєстровані форми:
```text
UO.LastJournalMessage() -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Оновлює вибір поля Line* так само, як Journal(0).

Перевірений фрагмент C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetJournalText`.

String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить пустий текст.


## Приклади

### Прочитати та зберегти текст

```vb
# Прочитати та зберегти текст
#
# Читає текст нового запису локального журналу.
#
# String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить порожній
# текст.

SUB Main()
    # Аргументів немає; text копіює останній останній рядок.
    # Друк після читання може стати останнім повідомленням.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає; text копіює останній останній рядок.
- Друк після читання може стати останнім повідомленням.

### Перевірити підрядок

```vb
# Перевірити підрядок
#
# Читає текст нового запису локального журналу.
#
# String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить порожній
# текст.

SUB Main()
    # InStr повертає позицію від 1 чи 0. Перевіряється лише один останній рядок.
    # Для пошуку журналу використовуйте InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- InStr повертає позицію від 1 чи 0. Перевіряється лише один останній рядок.
- Для пошуку журналу використовуйте InJournal.

### Порівняти з результатом пошуку

```vb
# Порівняти з результатом пошуку
#
# Читає текст нового запису локального журналу.
#
# String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить порожній
# текст.

SUB Main()
    # matched зберігається до читання latest, тому не змінюється під час нового вибору.
    # Останнє повідомлення може відрізнятись від знайденого; found > 0 означає успішний пошук.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Пояснення параметрів і виконання:**

- matched зберігається до читання latest, тому не змінюється під час нового вибору.
- Останнє повідомлення може відрізнятись від знайденого; found > 0 означає успішний пошук.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
