# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очікує відповідне повідомлення у локальному журналі.

## Точний синтаксис

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Параметри

- `StartTime` — Обов'язкова початкова позначка: Integer Now() у мілісекундах, 0 – початок виконання. Також приймається Decimal OLE date із LineTime (сучасні дати 20000…100000 днів). Цілі 20000…100000 завжди мілісекунди, не дата. Не передавайте вік запису.
- `Str` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон. Пошук без урахування регістру.
- `MaxWaitTimeMS` — Обов'язковий тайм-аут Integer в мілісекундах; позитивне значення обмежує очікування, 0 означає чекати без обмеження. Негативні значення обмежуються 0. Зупинка скрипта перериває очікування.

## Повертає

Boolean - TRUE при знайденому тексті, FALSE при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатись як 1/0.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Початкова межа фіксується під час виклику, опитування йде приблизно кожні 25 мс. Саме очікування не викликає навички чи предмета. LineCount після очікування відноситься до останнього пошуку.
- Для фільтру лише системних рядків використовуйте WaitJournalLineSystem.
- Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Очікує відповідне повідомлення у локальному журналі.

Зареєстровані форми:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Початкова межа фіксується під час виклику, опитування йде приблизно кожні 25 мс. Саме очікування не викликає навички чи предмета. LineCount після очікування відноситься до останнього пошуку.

Перевірений фрагмент C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Для фільтру лише системних рядків використовуйте WaitJournalLineSystem.

Перевірений фрагмент C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник:  .

Перевірений фрагмент C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `InJournalBetweenTimes`.

#### 5. Wait

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Первинний довідник:  .

Перевірений фрагмент C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Wait`.

Boolean - TRUE при знайденому тексті, FALSE при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатись як 1/0.


## Приклади

### Очікування після збереженої мітки

```vb
# Очікування після збереженої мітки
#
# Очікує відповідне повідомлення у локальному журналі.
#
# Boolean - TRUE при знайденому тексті, FALSE при позитивному тайм-ауті без збігу. Це не
# індекс та не кількість. У скрипті логічні значення також можуть відображатись як 1/0.

SUB Main()
    # started – кордон до очікування. 3000 – максимум очікування в мілісекундах. Шаблон містить два
    # результату.
    # FALSE – текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- started – кордон до очікування. 3000 – максимум очікування в мілісекундах. Шаблон містить два результати.
- FALSE – текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

### Коротка перевірка з початку виконання

```vb
# Коротка перевірка з початку виконання
#
# Очікує відповідне повідомлення у локальному журналі.
#
# Boolean - TRUE при знайденому тексті, FALSE при позитивному тайм-ауті без збігу. Це не
# індекс та не кількість. У скрипті логічні значення також можуть відображатись як 1/0.

SUB Main()
    # 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
    # Знайдений рядок може перебувати в журналі до виклику.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
- Знайдений рядок може перебувати в журналі до виклику.

### Календарна межа обраного рядка

```vb
# Календарна межа обраного рядка
#
# Очікує відповідне повідомлення у локальному журналі.
#
# Boolean - TRUE при знайденому тексті, FALSE при позитивному тайм-ауті без збігу. Це не
# індекс та не кількість. У скрипті логічні значення також можуть відображатись як 1/0.

SUB Main()
    # stamp зберігає Decimal LineTime без CInt/STR: це календарна дата без Now(). 1500 -
    # мілісекунди очікування.
    # Кордон вмикається. Вибраний рядок може підійти, якщо містить response.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- stamp зберігає Decimal LineTime без CInt/STR: це календарна дата без Now(). 1500 - мілісекунди очікування.
- Кордон вмикається. Вибраний рядок може підійти, якщо містить response.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
