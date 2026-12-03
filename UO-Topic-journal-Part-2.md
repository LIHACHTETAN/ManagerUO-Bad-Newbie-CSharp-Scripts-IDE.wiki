[Українська](UO-Topic-journal-Part-2) · [Русский](RU-UO-Topic-journal-Part-2) · [English](EN-UO-Topic-journal-Part-2) · [Deutsch](DE-UO-Topic-journal-Part-2) · [Français](FR-UO-Topic-journal-Part-2) · [Italiano](IT-UO-Topic-journal-Part-2) · [Español](ES-UO-Topic-journal-Part-2) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2) · [日本語](JA-UO-Topic-journal-Part-2) · [한국어](KO-UO-Topic-journal-Part-2)

# Журнал повідомлень — 2

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

## Частини довідника

[1](UO-Topic-journal) · [2](UO-Topic-journal-Part-2)

## Повний опис команд

---

<a name="uo-waitjournalline"></a>
## UO.WaitJournalLine

[Українська](UO-Topic-journal-Part-2#uo-waitjournalline) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitjournalline) · [English](EN-UO-Topic-journal-Part-2#uo-waitjournalline) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitjournalline) · [Français](FR-UO-Topic-journal-Part-2#uo-waitjournalline) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitjournalline) · [Español](ES-UO-Topic-journal-Part-2#uo-waitjournalline) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournalline) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitjournalline) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitjournalline)

<a name="uo-waitjournalline-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

Очікує відповідне повідомлення у локальному журналі.

<a name="uo-waitjournalline-параметри"></a>
### Параметри

- `startTime` — Обов'язкова початкова мітка: int Now() у мілісекундах, 0 — початок виконання. Також приймається double OLE date з LineTime (сучасні дати 20000…100000 днів). Цілі 20000…100000 завжди мілісекунди, не дата. Не передавайте вік запису.
- `str` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон. Пошук без урахування регістру.
- `maxWaitTimeMS` — Обов'язковий int тайм-аут у мілісекундах; позитивне значення обмежує очікування, 0 означає чекати без обмеження. Негативні значення обмежуються 0. Зупинка скрипта перериває очікування.

<a name="uo-waitjournalline-повернене-значення"></a>
### Повернене значення

bool — true при знайденому тексті, false при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатися як 1/0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-waitjournalline-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.
- Для фільтру лише системних рядків використовуйте WaitJournalLineSystem.

<a name="uo-waitjournalline-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitjournalline-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitjournalline-1-очікування-після-збереженої-мітки--прямий-скрипт"></a>
#### 1. Очікування після збереженої мітки – прямий скрипт

**Параметри та порядок виконання:**

- started – кордон до очікування. 3000 - максимум очікування в мілісекундах. Шаблон містить два результати.
- false - текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitjournalline-2-коротка-перевірка-з-початку-виконання--функція-сценарію"></a>
#### 2. Коротка перевірка з початку виконання – функція сценарію

**Параметри та порядок виконання:**

- 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
- Знайдений рядок може перебувати в журналі до виклику.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitjournalline-3-календарна-межа-вибраного-рядка--клас-сценарію"></a>
#### 3. Календарна межа вибраного рядка – клас сценарію

**Параметри та порядок виконання:**

- stamp зберігає double LineTime без Convert.ToInt32/Convert.ToString: це календарна дата, не Now(). 1500 - мілісекунди очікування.
- Кордон вмикається. Вибраний рядок сам може підійти, якщо містить відповідь.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-waitjournalline-execution"></a>
### Виконання в рушії

- [`WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd). Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitjournalline-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**Параметри:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[Українська](UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [English](EN-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Français](FR-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Español](ES-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

<a name="uo-waitjournallinesystem-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

Очікує відповідне повідомлення з ім'ям автора System.

<a name="uo-waitjournallinesystem-параметри"></a>
### Параметри

- `startTime` — Обов'язкова початкова мітка: int Now() у мілісекундах, 0 — початок виконання. Також приймається double OLE date з LineTime (сучасні дати 20000…100000 днів). Цілі 20000…100000 завжди мілісекунди, не дата. Не передавайте вік запису.
- `str` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон. Пошук без урахування регістру.
- `maxWaitTimeMS` — Обов'язковий int тайм-аут у мілісекундах; позитивне значення обмежує очікування, 0 означає чекати без обмеження. Негативні значення обмежуються 0. Зупинка скрипта перериває очікування.

<a name="uo-waitjournallinesystem-повернене-значення"></a>
### Повернене значення

bool — true при знайденому тексті, false при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатися як 1/0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-waitjournallinesystem-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.
- У цій адаптації System визначається ім'ям автора без урахування регістру; команда працює із загальним журналом ClassicUO.

<a name="uo-waitjournallinesystem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitjournallinesystem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitjournallinesystem-1-очікування-після-збереженої-мітки--прямий-скрипт"></a>
#### 1. Очікування після збереженої мітки – прямий скрипт

**Параметри та порядок виконання:**

- started – кордон до очікування. 3000 - максимум очікування в мілісекундах. Шаблон містить два результати.
- false - текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitjournallinesystem-2-коротка-перевірка-з-початку-виконання--функція-сценарію"></a>
#### 2. Коротка перевірка з початку виконання – функція сценарію

**Параметри та порядок виконання:**

- 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
- Знайдений рядок може перебувати в журналі до виклику.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitjournallinesystem-3-календарна-межа-вибраного-рядка--клас-сценарію"></a>
#### 3. Календарна межа вибраного рядка – клас сценарію

**Параметри та порядок виконання:**

- stamp зберігає double LineTime без Convert.ToInt32/Convert.ToString: це календарна дата, не Now(). 1500 - мілісекунди очікування.
- Кордон вмикається. Вибраний рядок сам може підійти, якщо містить відповідь.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-waitjournallinesystem-execution"></a>
### Виконання в рушії

- [`WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd). Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitjournallinesystem-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**Параметри:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingforjournaltext"></a>
## UO.WaitingForJournalText

[Українська](UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [English](EN-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Français](FR-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Español](ES-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

<a name="uo-waitingforjournaltext-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase, object? skillNameOrObjectId);
```

Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.

<a name="uo-waitingforjournaltext-параметри"></a>
### Параметри

- `startTime` - Обов'язкова мітка Now(), int мілісекунд від початку runtime. Перевіряються рядки з міткою не менше startTime; 0 включає записи з нульовою міткою.
- `maxDelay` — Обов'язковий максимум очікування в мілісекундах. 0 та негативні значення означають один негайний прохід, а не нескінченне очікування.
- `text` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `equals` - Необов'язковий int: 0 (за замовчуванням) - підрядок; ненульове значення - весь текст має збігатися з однією альтернативою.
- `ignoreCase` - Необов'язковий int: 0 (за замовчуванням) - враховувати регістр; ненульове - не враховувати.
- `skillNameOrObjectId` — Необов'язкова навичка по імені, serial/hex-рядок або аліас об'єкта, що дозволяється. Спочатку розпізнається назва навички, інакше використовується об'єкт. 0/порожній рядок відключають дію. Навичка/предмет запускається один раз перед пошуком.

<a name="uo-waitingforjournaltext-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає, не привласнюйте виклик змінної. Після завершення GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

<a name="uo-waitingforjournaltext-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для bool результату використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

<a name="uo-waitingforjournaltext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-waitingforjournaltext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitingForJournalText");
UO.WaitingForJournalText(Now(), 2000, "notice");
```

<a name="uo-waitingforjournaltext-1-чекати-на-один-підрядок--прямий-скрипт"></a>
#### 1. Чекати на один підрядок — прямий скрипт

**Параметри та порядок виконання:**

- startTime - мітка до очікування; maxDelay=2000 мс; порівняння підрядки з урахуванням регістру.
- Команда не повертає true/false: перевіряється обраний запис.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingforjournaltext-2-точний-збіг-без-регістру--функція-сценарію"></a>
#### 2. Точний збіг без регістру – функція сценарію

**Параметри та порядок виконання:**

- startTime=0; maxDelay=0 - один прохід. equals = 1 - весь текст, ignoreCase - 1 - без регістра.
- Виводиться номер альтернативи 0 або 1; довгий рядок із додатковими словами не підійде.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingforjournaltext-3-запустити-навичку-та-чекати-на-результат--клас-сценарію"></a>
#### 3. Запустити навичку та чекати на результат — клас сценарію

**Параметри та порядок виконання:**

- Шостий аргумент Hiding запускає навичку один раз. equals = 0 - підрядок, ignoreCase - 1 - без регістра.
- Слова hidden/failed – приклади, замініть текст свого сервера. Замість навички можна вказати serial або lastobject для використання предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingforjournaltext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text--uowaitingforjournaltextintegerintegerstring"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text)` — `UO.WaitingForJournalText(Integer,Integer,String)`

**Параметри:** `startTime` (Integer), `maxDelay` (Integer), `text` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-6#helper-60c509d6f676290f).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals--uowaitingforjournaltextintegerintegerstringinteger"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer)`

**Параметри:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-7#helper-7079f0ee6b874760).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals-ignorecase--uowaitingforjournaltextintegerintegerstringintegerinteger"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer)`

**Параметри:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-C#helper-ce2381fc2620aeb5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals-ignorecase-skillnameorobjectid--uowaitingforjournaltextintegerintegerstringintegerintegerany"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, skillNameOrObjectId)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer,Any)`

**Параметри:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer), `skillNameOrObjectId` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-A#helper-a2530ebebb1f3490).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillNameOrObjectId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(entry.Timestamp)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, timeout)))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)

        {

            int timeout = Math.Max(0, maxDelay);

            bool exactMatch = equals != 0;

            bool caseInsensitive = ignoreCase != 0;

            string pattern = text ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            SelectJournalEntry(null);



            TriggerWaitAction(skillNameOrObjectId);



            do

            {

                int journalCount = Math.Max(0, bridge.JournalEntryCount());

                for (int index = 0; index < journalCount; index++)

                {

                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);

                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);

                    if (lineTime < 0 || lineTime < startTime)

                        continue;



                    string journalText = entry.Text;

                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);

                    if (matchId >= 0)

                    {

                        SelectJournalEntry(entry);

                        foundedTextId = matchId;

                        return;

                    }

                }

                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));

            }

            while (true);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
