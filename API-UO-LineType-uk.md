# UO.LineType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає категорію тексту вибраного запису журналу.

## Точний синтаксис

```text
UO.LineType() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору 0. Це категорія відображення не serial, не graphic і не MessageType.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Повертає категорію тексту вибраного запису журналу.

Зареєстровані форми:
```text
UO.LineType() -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору 0. Це категорія відображення не serial, не graphic і не MessageType.


## Приклади

### Читати поле після пошуку

```vb
# Читати поле після пошуку
#
# Повертає категорію тексту вибраного запису журналу.
#
# Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору
# 0. Це категорія відображення не serial, не graphic і не MessageType.

SUB Main()
    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного
    # пошуку.
    # Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору
    # 0. Це категорія відображення не serial, не graphic і не MessageType.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineType()
        UO.Print('Text category: ' + STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору 0. Це категорія відображення не serial, не graphic і не MessageType.

### Прочитати поле конкретного рядка

```vb
# Прочитати поле конкретного рядка
#
# Повертає категорію тексту вибраного запису журналу.
#
# Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору
# 0. Це категорія відображення не serial, не graphic і не MessageType.

SUB Main()
    # Journal(0) вибирає новий запис. index та value читаються до Print.
    # Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або порожнього поля.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineType()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Journal(0) вибирає новий запис. index та value читаються до Print.
- Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або порожнього поля.

### Зберегти поле перед наступним пошуком

```vb
# Зберегти поле перед наступним пошуком
#
# Повертає категорію тексту вибраного запису журналу.
#
# Integer - категорія TextType клієнта: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Без вибору
# 0. Це категорія відображення не serial, не graphic і не MessageType.

SUB Main()
    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію
    # потрібного поля.
    # Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
- Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

---

[ru](API-UO-LineType) · [en](API-UO-LineType-en) · [uk](API-UO-LineType-uk) · [de](API-UO-LineType-de) · [fr](API-UO-LineType-fr) · [it](API-UO-LineType-it) · [es](API-UO-LineType-es) · [zh-tw](API-UO-LineType-zh-tw) · [ja](API-UO-LineType-ja) · [ko](API-UO-LineType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
