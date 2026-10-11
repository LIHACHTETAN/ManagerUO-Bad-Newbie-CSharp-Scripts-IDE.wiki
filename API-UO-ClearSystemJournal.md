[Українська](API-UO-ClearSystemJournal) · [Русский](RU-API-UO-ClearSystemJournal) · [English](EN-API-UO-ClearSystemJournal) · [Deutsch](DE-API-UO-ClearSystemJournal) · [Français](FR-API-UO-ClearSystemJournal) · [Italiano](IT-API-UO-ClearSystemJournal) · [Español](ES-API-UO-ClearSystemJournal) · [繁體中文](ZH-TW-API-UO-ClearSystemJournal) · [日本語](JA-API-UO-ClearSystemJournal) · [한국어](KO-API-UO-ClearSystemJournal)

# UO.ClearSystemJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearSystemJournal();
```

Видаляє рядки з іменем автора System.

## Параметри

Параметрів немає.

## Повернене значення

void - немає значення, що повертається. Чи не повертає кількість віддалених рядків. Лічильник збігів та вибір поточного скрипту скидаються.

## Поведінка

- Загальний буфер доступний усім скриптам: віддалені рядки перестають перебувати. Знімки, раніше збережені іншими скриптами, можуть залишитися, але їх індекс стане -1.
- System розпізнається на ім'я автора без урахування регістру; це фільтр загального журналу ClassicUO.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити вибрану область журналу – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. Видаляються лише рядки System.
- Лічильник останнього пошуку стає 0; Print після очищення може додати новий рядок.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Очистити перед очікуванням – функція сценарію

**Параметри та порядок виконання:**

- Очищення виконується до збереження тимчасової мітки. 1000 - обмежене очікування в мілісекундах.
- Для виключення старих повідомлень зазвичай достатньо мітки часу; очищення стосується і інших скриптів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Перевірити скидання вибраного запису – клас сценарію

**Параметри та порядок виконання:**

- Після очищення через поточний скрипт index=-1, навіть якщо видалялася лише частина буфера.
- Змінна текст зберігає раніше прочитану копію, а GetFoundedText вже очищено.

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
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
