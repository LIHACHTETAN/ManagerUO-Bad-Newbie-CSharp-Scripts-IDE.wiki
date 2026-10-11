[Українська](API-UO-LineIndex) · [Русский](RU-API-UO-LineIndex) · [English](EN-API-UO-LineIndex) · [Deutsch](DE-API-UO-LineIndex) · [Français](FR-API-UO-LineIndex) · [Italiano](IT-API-UO-LineIndex) · [Español](ES-API-UO-LineIndex) · [繁體中文](ZH-TW-API-UO-LineIndex) · [日本語](JA-API-UO-LineIndex) · [한국어](KO-API-UO-LineIndex)

# UO.LineIndex

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.LineIndex();
```

Повертає поточний індекс вибраного запису, якщо він зберігається в журналі.

## Параметри

Параметрів немає.

## Повернене значення

int — поточний індекс від 0 (найновіший рядок). -1 означає, що вибору немає або вибраний запис вже видалено/витіснено. Це не результат InJournal: з індексу не потрібно віднімати 1.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Індекс перераховується з ідентичності запису. Нові повідомлення збільшують його. Старий збережений індекс не є постійним ID; для тексту безпечніше GetFoundedText.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Індекс знайденого запису – прямий скрипт

**Параметри та порядок виконання:**

- Getter без аргументів читає вибір поточного сценарію. 0 - новий рядок, -1 - немає рядка в поточному буфері.
- Текст береться зі збереженого запису, щоб нові повідомлення не підмінили його.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перевірити пряме читання – функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає останній запис; перевірка виключає пустий журнал.
- Порожній text допускається у запису, що діє.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Оновити індекс після очікування – клас сценарію

**Параметри та порядок виконання:**

- Очікування 100 мс дозволяє прийти до нових повідомлень. after заново знаходить той самий запис.
- after може збільшитись або стати -1 при видаленні; GetFoundedText все ще містить збережений текст.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
