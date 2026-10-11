[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.

## Параметри

- `pattern` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `Convert.ToString` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `maxLinesOrIgnoreCase` - Тільки форма з двох аргументів: -1 - весь доступний журнал без урахування регістру; 0 — не перевіряти жодного рядка; позитивне число — перевірити трохи більше цієї кількості останніх рядків з урахуванням регістру. Інші негативні значення обмежуються 0.
- `serial` — Третій та наступні аргументи включають розширену форму. Другий аргумент цієї форми - числовий serial автора повідомлення, не graphic/type. -1 відключає фільтр; 0 вибирає serial=0. Hex-рядок з числом також перетворюється на число; ім'я аліасу об'єкта тут не дозволяється.
- `color` - Третій аргумент розширеної форми - числовий UO hue; -1 або 0xFFFF відключають фільтр. 0 вибирає hue=0. Це не RGB.
- `startTime` — Необов'язкова початкова мітка Now(), int у мілісекундах. При заданому позитивному endTime значення startTime=0 означає початок виконання. Якщо обидві позначки відсутні/непозитивні, фільтра часу немає.
- `endTime` — Необов'язкова кінцева мітка Now(), int у мілісекундах. Немає або 0 — поточний час. Порядок позитивних кордонів несуттєвий. Майбутня позначка обмежується поточним часом.
- `newestOnly` — Необов'язковий bool, за замовчуванням false. true припиняє пошук після першого збігу; LineCount тоді 0 або 1. false підраховує всі відповідні рядки, вибираючи все одно найновіший.
- `caseSensitive` — Необов'язковий bool розширеної форми, за замовчуванням false. true враховує регістр. Форма тільки з pattern, навпаки, завжди враховує регістр.

## Повернене значення
int: 0 — відповідного рядка немає; позитивне число — позиція найновішого відповідного запису, рахуючи від кінця всього журналу, починаючи з 1. Це не кількість збігів і не номер альтернативи шаблону. Для нульового індексу використовуйте LineIndex/GetFoundedTextIndex, для кількості збігів - LineCount, для номера альтернативи - GetFoundedTextID. Наступні нові повідомлення можуть змінити індекс, але збережені поля вибраного запису залишаються доступними.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Пошук не очікує на новий текст. Порожній шаблон у поточному InJournal підходить будь-якому рядку, але не задає ID альтернативи; для перевірки наявності рядків використовуйте HighJournal/LowJournal.
- Форма з двох аргументів задає ліміт/реєстр, а не serial. Для serial обов'язково передати також color. Одноаргументний SetJournalLine може обмежити область пошуку.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() надає host поточного виконання: це ціле число мілісекунд тих же native-годин, які використовує журнал. Не замінюйте його Environment.TickCount, Unix-часом або власним Stopwatch: початок відліку буде іншим. У звичайній програмі .cs/.csproj викликайте context.Now() у переданого CSharpScriptGlobals.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити повідомлення з урахуванням регістру - прямий скрипт

**Параметри та порядок виконання:**

- pattern = You see - підрядок, регістр важливий. found=0 означає відсутність.
- Текст копіюється зі знайденого запису; надходження нового повідомлення не замінює його.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Декілька результатів без урахування регістру — функція сценарію

**Параметри та порядок виконання:**

- Другий аргумент -1 знімає ліміт рядків та відключає облік регістру.
- outcome=0 для success, 1 для failed; це номер альтернативи, що не ID говорить.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити лише двадцять останніх рядків – клас сценарію

**Параметри та порядок виконання:**

- 20 — максимум рядків, що перевіряються, регістр важливий. matches - кількість відповідних рядків у перевіреній області.
- found містить позицію плюс 1, а не matches. Запис діагностичного тексту також може поповнити журнал.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Усі розширені параметри – прямий скрипт

**Параметри та порядок виконання:**

- serial = 0x00001234 - приклад автора, color = 0x0044 - hue. Замініть реальні значення. started/endTime - мілісекундні мітки.
- true зупиняє пошук на першому рядку; false не враховує регістр. Очікування 350 мс окремо, InJournal сам не чекає.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Фільтр лише за часом – функція сценарію

**Параметри та порядок виконання:**

- serial=-1 та color=-1 відключають обидва фільтри. Дві мітки обмежують час.
- newestOnly та caseSensitive опущені: false та false. Без збігу повертається 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
