[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.

## Параметри

- `index` — Для форми (index,text): поточний індекс від 0, де 0 — новий рядок. Для форми (index): кількість старих рядків, що пропускаються від початку внутрішнього буфера, не індекс Journal; 0 знімає обмеження. Негативна одноаргументна межа обмежується 0.
- `StringIndex` — Ім'я index у сумісній двоаргументній реєстрації: поточний індекс Journal від 0.
- `text` — Новий текст існуючого рядка, включаючи пустий рядок. Обов'язковий у вигляді заміни тексту.
- `Text` — Те саме значення text у сумісній реєстрації.

## Повернене значення

void - немає значення, що повертається. За неправильного індексу двоаргументна форма нічого не змінює. Одноаргументна форма не змінює тексту.

## Поведінка

- Заміна локальна, сервер нічого не відправляється. Поля автора/часу зберігаються. Вже вибраний знімок тексту залишається незмінним до повторного Journal або пошуку.
- Одноаргументна межа - застаріле розширення: кількість старих рядків у поточному буфері; при витісненні/видаленні записів його зміст зсувається. Для надійного кордону між діями використовуйте InJournalBetweenTimes з Now().

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Позначити останній рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - новий рядок; другий аргумент - її новий повний текст.
- Це змінює локальний буфер. Між читанням та записом можуть надходити нові повідомлення; індекс не є постійним ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Замінити текст порожнім рядком – функція сценарію

**Параметри та порядок виконання:**

- Порожній рядок замінює текст, але не видаляє запис та його автора.
- Неправильний індекс пропускається. exists може бути true навіть за text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Зняти обмеження пошуку – клас сценарію

**Параметри та порядок виконання:**

- Один аргумент 0 означає не пропускати старі рядки; це інша форма команди.
- Пошук без обмеження та без урахування регістру. Жодний текст цією формою не замінюється.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
