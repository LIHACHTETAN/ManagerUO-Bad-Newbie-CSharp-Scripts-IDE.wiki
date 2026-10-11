[Українська](API-UO-GetJournal) · [Русский](RU-API-UO-GetJournal) · [English](EN-API-UO-GetJournal) · [Deutsch](DE-API-UO-GetJournal) · [Français](FR-API-UO-GetJournal) · [Italiano](IT-API-UO-GetJournal) · [Español](ES-API-UO-GetJournal) · [繁體中文](ZH-TW-API-UO-GetJournal) · [日本語](JA-API-UO-GetJournal) · [한국어](KO-API-UO-GetJournal)

# UO.GetJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetJournal(object? arg0);
```

Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.

## Параметри

- `index` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.
- `StringIndex` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

## Повернене значення

string — текст рядка або порожній рядок при неправильному індексі/порожньому журналі. У існуючому рядку текст може бути порожнім: після читання LineIndex >= 0 підтверджує, що запис був вибраний. Це не кількість рядків.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Пряме читання скидає ID альтернативи; GetFoundedTextID/FoundedParamId після нього дають 0. Сам Journal не перераховує LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Останній рядок та його автор — прямий скрипт

**Параметри та порядок виконання:**

- 0 — найновіший рядок. Спочатку читаються текст та автор, потім виводиться результат.
- Print може додати повідомлення; збережені text/author відносяться до попереднього вибраного запису.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

### 2. Попередній рядок, якщо він існує, — функція сценарію.

**Параметри та порядок виконання:**

- 1 - попередній запис, HighJournal - максимальний доступний індекс.
- Журнал може змінюватись між дзвінками. Для даних знайденого рядка використовуйте GetFoundedText.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Відрізнити порожній текст від відсутності рядка – клас сценарію

**Параметри та порядок виконання:**

- LineIndex=-1 означає відсутність/видалення вибраного запису. Len(text)=0 саме собою цього означає.
- Зберігайте результат перевірки до діагностичного висновку, який поповнює журнал.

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
