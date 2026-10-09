# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає текст нового запису локального журналу.

## Точний синтаксис

```text
UO.LastMessage() -> String
```

## Параметри

Параметрів немає.

## Повертає

String - текст нового запису; порожній рядок, якщо журналу немає або сам запис містить пустий текст.

## Поведінка

- Цей getter читає новий запис, але зберігає попередній вибір GetFoundedText/Line*. Щоб вибрати останній запис, використовуйте LastJournalMessage або Journal(0).
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. LastMessage

Читає текст нового запису локального журналу.

Зареєстровані форми:
```text
UO.LastMessage() -> String
```

Цей getter читає новий запис, але зберігає попередній вибір GetFoundedText/Line*. Щоб вибрати останній запис, використовуйте LastJournalMessage або Journal(0).

Перевірений фрагмент C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `LastMessage`.

#### 2. LastMessage

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

Перевірений фрагмент C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `LastMessage`.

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

    VAR text = UO.LastMessage()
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

    VAR text = UO.LastMessage()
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
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Пояснення параметрів і виконання:**

- matched зберігається до читання latest, тому не змінюється під час нового вибору.
- Останнє повідомлення може відрізнятись від знайденого; found > 0 означає успішний пошук.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
