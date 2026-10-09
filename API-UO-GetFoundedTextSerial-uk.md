# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає автора вибраного запису журналу serial.

## Точний синтаксис

```text
UO.GetFoundedTextSerial() -> String
```

## Параметри

Параметрів немає.

## Повертає

String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не предмет type і не індекс журналу.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetFoundedTextSerial

Повертає автора вибраного запису журналу serial. Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір. Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку. Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetFoundedTextSerial`.

Підсумок зовнішньої команди: String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не предмет type і не індекс журналу.


## Приклади

### Читати поле після пошуку

```vb
# Читати поле після пошуку
#
# Повертає автора вибраного запису журналу serial.
#
# String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не
# предмет type і не індекс журналу.

SUB Main()
    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного
    # пошуку.
    # String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не
    # предмет type і не індекс журналу.

    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не предмет type і не індекс журналу.

### Прочитати поле конкретного рядка

```vb
# Прочитати поле конкретного рядка
#
# Повертає автора вибраного запису журналу serial.
#
# String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не
# предмет type і не індекс журналу.

SUB Main()
    # Journal(0) вибирає новий запис. index та value читаються до Print.
    # Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або
    # порожнього поля.

    # Journal(0) вибирає новий запис. index та value читаються до Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Повертає автора вибраного запису журналу serial.
#
# String - serial автора у форматі 0x00001234 (8 hex-цифр). Без вибору - 0x00000000. Це не
# предмет type і не індекс журналу.

SUB Main()
    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного
    # поля.
    # Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
- Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
