[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.

## Параметри

- `pattern` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `text` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `startTime` — Обов'язкова мітка Now(): int мілісекунд від початку runtime. 0 - початок виконання. Це не вік запису та не дробова дата LineTime.
- `endTime` — Необов'язкова кінцева мітка Now(). Якщо опущена або непозитивна, використовується поточний час. Позитивні межі можна передати у зворотному порядку; майбутній кордон обмежується поточним часом.
- `limit` — Необов'язковий четвертий аргумент: -1 — без ліміту та без урахування регістру; позитивне число - максимум рядків в інтервалі з урахуванням регістру; 0 та негативні значення крім -1 — не перевіряти рядки.
- `maxLinesOrIgnoreCase` — Інше ім'я четвертого аргументу limit у сумісній реєстрації: -1 відключає ліміт та облік регістру, інакше невід'ємний ліміт рядків.

## Повернене значення
int: 0 — відповідного рядка немає; позитивне число — позиція найновішого відповідного запису, рахуючи від кінця всього журналу, починаючи з 1. Це не кількість збігів і не номер альтернативи шаблону. Для нульового індексу використовуйте LineIndex/GetFoundedTextIndex, для кількості збігів - LineCount, для номера альтернативи - GetFoundedTextID. Наступні нові повідомлення можуть змінити індекс, але збережені поля вибраного запису залишаються доступними.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- У формах із двох або трьох аргументів регістр враховується. Кордони включаються. Обчислення інтервалу не зупиняє скрипт.
- Тут передавайте цілі мітки Now(). LineTime повертає іншу одиницю. Первинний довідник: .

Now() надає host поточного виконання: це ціле число мілісекунд тих же native-годин, які використовує журнал. Не замінюйте його Environment.TickCount, Unix-часом або власним Stopwatch: початок відліку буде іншим. У звичайній програмі .cs/.csproj викликайте context.Now() у переданого CSharpScriptGlobals.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити повідомлення після дії – прямий скрипт

**Параметри та порядок виконання:**

- started зберігається до UseSkill. endTime опущено - до поточного часу; hidden – приклад серверного тексту.
- Регістр враховується. Повідомлення не доводить поточного статусу; UO.Hidden() читає стан персонажа.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Зафіксований інтервал від початку – функція сценарію

**Параметри та порядок виконання:**

- startTime=0 - початок виконання; ended - збережена кінцева мітка в мілісекундах.
- Нові повідомлення після ended не включаються. Старі записи до запуску runtime також поза інтервалом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Інтервал та альтернативи без урахування регістру – клас сценарію

**Параметри та порядок виконання:**

- Останній -1 знімає обмеження рядків та вимикає регістр. Третій аргумент – кінцева мітка, не затримка.
- Результат ID: 0 для success, 1 для failed. Перевірка found > 0 є обов'язковою.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
