# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає колір вибраного запису журналу.

## Точний синтаксис

```text
UO.GetFoundedTextColor() -> String
```

## Параметри

Параметрів немає.

## Повертає

String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у повідомлення. Це не RGB.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetFoundedTextColor

Повертає колір вибраного запису журналу. Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір. Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку. Первинний довідник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetFoundedTextColor`.

Підсумок зовнішньої команди: String - UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у повідомлення. Це не RGB.


## Приклади

### Читати поле після пошуку

```vb
# Читати поле після пошуку
#
# Повертає колір вибраного запису журналу.
#
# String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у
# повідомлення. Це не RGB.

SUB Main()
    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного
    # пошуку.
    # String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у
    # повідомлення. Це не RGB.

    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у повідомлення. Це не RGB.

### Прочитати поле конкретного рядка

```vb
# Прочитати поле конкретного рядка
#
# Повертає колір вибраного запису журналу.
#
# String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у
# повідомлення. Це не RGB.

SUB Main()
    # Journal(0) вибирає новий запис. index та value читаються до Print.
    # Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або
    # порожнього поля.

    # Journal(0) вибирає новий запис. index та value читаються до Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# Повертає колір вибраного запису журналу.
#
# String — UO hue у форматі 0x0044 (4 hex-цифри). Без вибору - 0x0000; hue=0 також допустимо у
# повідомлення. Це не RGB.

SUB Main()
    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного
    # поля.
    # Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
- Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
