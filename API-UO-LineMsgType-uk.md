# UO.LineMsgType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає тип мережного повідомлення вибраного запису журналу.

## Точний синтаксис

```text
UO.LineMsgType() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх прикладів.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Повертає тип мережного повідомлення вибраного запису журналу.

Зареєстровані форми:
```text
UO.LineMsgType() -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх прикладів.


## Приклади

### Читати поле після пошуку

```vb
# Читати поле після пошуку
#
# Повертає тип мережного повідомлення вибраного запису журналу.
#
# Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх
# прикладів.

SUB Main()
    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного
    # пошуку.
    # Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
    # Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
    # Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх
    # прикладів.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineMsgType()
        UO.Print('Message type: ' + STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх прикладів.

### Прочитати поле конкретного рядка

```vb
# Прочитати поле конкретного рядка
#
# Повертає тип мережного повідомлення вибраного запису журналу.
#
# Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх
# прикладів.

SUB Main()
    # Journal(0) вибирає новий запис. index та value читаються до Print.
    # Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або порожнього поля.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineMsgType()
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
# Повертає тип мережного повідомлення вибраного запису журналу.
#
# Integer - код MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. Без вибору 0. Це коди Classic UO; не замінюйте їх різними числами зі сторонніх
# прикладів.

SUB Main()
    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію
    # потрібного поля.
    # Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineMsgType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
- Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

---

[ru](API-UO-LineMsgType) · [en](API-UO-LineMsgType-en) · [uk](API-UO-LineMsgType-uk) · [de](API-UO-LineMsgType-de) · [fr](API-UO-LineMsgType-fr) · [it](API-UO-LineMsgType-it) · [es](API-UO-LineMsgType-es) · [zh-tw](API-UO-LineMsgType-zh-tw) · [ja](API-UO-LineMsgType-ja) · [ko](API-UO-LineMsgType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
