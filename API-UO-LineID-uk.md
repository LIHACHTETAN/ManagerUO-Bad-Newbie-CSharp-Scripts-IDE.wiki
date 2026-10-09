# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає числовий serial автора вибраного запису журналу.

## Точний синтаксис

```text
UO.LineID() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не graphic/type.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.
- Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Повертає числовий serial автора вибраного запису журналу.

Зареєстровані форми:
```text
UO.LineID() -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не graphic/type.


## Приклади

### Читати поле після пошуку

```vb
# Читати поле після пошуку
#
# Повертає числовий serial автора вибраного запису журналу.
#
# Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число
# через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не
# graphic/type.

SUB Main()
    # notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного
    # пошуку.
    # Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число
    # через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не graphic/type.

### Прочитати поле конкретного рядка

```vb
# Прочитати поле конкретного рядка
#
# Повертає числовий serial автора вибраного запису журналу.
#
# Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число
# через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не
# graphic/type.

SUB Main()
    # Journal(0) вибирає новий запис. index та value читаються до Print.
    # Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового або порожнього поля.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Повертає числовий serial автора вибраного запису журналу.
#
# Integer - 32-бітний serial автора. Без вибору - 0. Старший біт може дати негативне число
# через signed Integer; GetFoundedTextSerial зберігає повне hex-подання. Це не
# graphic/type.

SUB Main()
    # Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію
    # потрібного поля.
    # Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved містить копію потрібного поля.
- Збережена VAR не змінюється під час нового пошуку, очищення або надходження повідомлень.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
