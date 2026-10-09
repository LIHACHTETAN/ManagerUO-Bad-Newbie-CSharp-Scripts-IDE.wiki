# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.

## Точний синтаксис

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Параметри

- `pattern` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `Str` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `maxLinesOrIgnoreCase` — Лише форма двох аргументів: -1 — весь доступний журнал без урахування регістру; 0 - не перевіряти жодного рядка; позитивне число — перевірити трохи більше цієї кількості останніх рядків з урахуванням регістру. Інші негативні значення обмежуються 0.
- `serial` — Третій та наступні аргументи включають розширену форму. Другий аргумент цієї форми – числовий serial автора повідомлення, не graphic/type. -1 відключає фільтр; 0 вибирає serial=0. Hex-рядок з числом також перетворюється на число; ім'я аліасу об'єкта тут не дозволяється.
- `color` — Третій аргумент розширеної форми - числовий UO hue; -1 або 0xFFFF відключають фільтр. 0 вибирає hue=0. Це не RGB.
- `startTime` — Необов'язкова початкова мітка Now(), Integer у мілісекундах. При заданому позитивному endTime значення startTime=0 означає початок виконання. Якщо обидві позначки відсутні/непозитивні, фільтра часу немає.
- `endTime` — Необов'язкова кінцева мітка Now(), Integer у мілісекундах. Немає або 0 — поточний час. Порядок позитивних кордонів несуттєвий. Майбутня позначка обмежується поточним часом.
- `newestOnly` — Необов'язковий Boolean за замовчуванням FALSE. TRUE припиняє пошук після першого збігу; LineCount тоді 0 або 1. FALSE підраховує всі відповідні рядки, вибираючи все одно найновіший.
- `caseSensitive` — Необов'язковий Boolean розширеної форми за замовчуванням FALSE. TRUE враховує регістр. Форма тільки з pattern, навпаки, завжди враховує регістр.

## Повертає

Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1 - найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевірте result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Пошук не очікує на новий текст. Порожній шаблон у поточному InJournal підходить будь-якому рядку, але не ставить ID альтернативи; для перевірки наявності рядків використовуйте HighJournal/LowJournal.
- Форма двох аргументів задає ліміт/реєстр, а не serial. Для serial обов'язково передати також color. Одноаргументний SetJournalLine може обмежити область пошуку.
- Первинні довідники: https://forum.yoko.com.ua/viewtopic.php?p=27633;  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. InJournal

Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.

Зареєстровані форми:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InJournal`.

#### 2. InJournal

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Пошук не очікує на новий текст. Порожній шаблон у поточному InJournal підходить будь-якому рядку, але не ставить ID альтернативи; для перевірки наявності рядків використовуйте HighJournal/LowJournal.

Перевірений фрагмент C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InJournal`.

#### 3. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Форма двох аргументів задає ліміт/реєстр, а не serial. Для serial обов'язково передати також color. Одноаргументний SetJournalLine може обмежити область пошуку.

Перевірений фрагмент C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 4. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинні довідники: https://forum.yoko.com.ua/viewtopic.php?p=27633;  .

Перевірений фрагмент C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 5. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинні довідники: https://forum.yoko.com.ua/viewtopic.php?p=27633;  .

Перевірений фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 6. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинні довідники: https://forum.yoko.com.ua/viewtopic.php?p=27633;  .

Перевірений фрагмент C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1 - найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевірте result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.


## Приклади

### Перевірити повідомлення з урахуванням регістру

```vb
# Перевірити повідомлення з урахуванням регістру
#
# Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # pattern=You see - підрядок, регістр важливий. found=0 означає відсутність.
    # Текст копіюється зі знайденого запису; надходження нового повідомлення не замінює його.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- pattern=You see - підрядок, регістр важливий. found=0 означає відсутність.
- Текст копіюється зі знайденого запису; надходження нового повідомлення не замінює його.

### Декілька результатів без урахування регістру

```vb
# Декілька результатів без урахування регістру
#
# Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # Другий аргумент -1 знімає ліміт рядків та відключає облік регістру.
    # outcome=0 для success, 1 для failed; це номер альтернативи, що не говорить ID.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Другий аргумент -1 знімає ліміт рядків та відключає облік регістру.
- outcome=0 для success, 1 для failed; це номер альтернативи, що не говорить ID.

### Перевірити лише двадцять останніх рядків

```vb
# Перевірити лише двадцять останніх рядків
#
# Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # 20 — максимум рядків, що перевіряються, регістр важливий. matches — кількість відповідних рядків у
    # перевіреної області.
    # found містить позицію плюс 1, а не matches. Запис діагностичного тексту також може
    # поповнити журнал.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Пояснення параметрів і виконання:**

- 20 — максимум рядків, що перевіряються, регістр важливий. matches - кількість відповідних рядків у перевіреній області.
- found містить позицію плюс 1, а не matches. Запис діагностичного тексту також може поповнити журнал.

### Усі розширені параметри

```vb
# Усі розширені параметри
#
# Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # serial = 0x00001234 - приклад автора, color = 0x0044 - hue. Замініть реальні значення.
    # started/endTime — мілісекундні позначки.
    # TRUE зупиняє пошук на першому рядку; FALSE не враховує регістр. Очікування 350 мс
    # окремо, InJournal сам не чекає.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- serial = 0x00001234 - приклад автора, color = 0x0044 - hue. Замініть реальні значення. started/endTime - мілісекундні мітки.
- TRUE зупиняє пошук на першому рядку; FALSE не враховує регістр. Очікування 350 мс окремо, InJournal сам не чекає.

### Фільтр лише за часом

```vb
# Фільтр лише за часом
#
# Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # serial=-1 та color=-1 відключають обидва фільтри. Дві мітки обмежують час.
    # newestOnly та caseSensitive опущені: FALSE та FALSE. Без збігу повертається 0.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- serial=-1 та color=-1 відключають обидва фільтри. Дві мітки обмежують час.
- newestOnly та caseSensitive опущені: FALSE та FALSE. Без збігу повертається 0.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
