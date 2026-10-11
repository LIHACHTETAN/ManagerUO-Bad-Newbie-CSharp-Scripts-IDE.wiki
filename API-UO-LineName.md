[Українська](API-UO-LineName) · [Русский](RU-API-UO-LineName) · [English](EN-API-UO-LineName) · [Deutsch](DE-API-UO-LineName) · [Français](FR-API-UO-LineName) · [Italiano](IT-API-UO-LineName) · [Español](ES-API-UO-LineName) · [繁體中文](ZH-TW-API-UO-LineName) · [日本語](JA-API-UO-LineName) · [한국어](KO-API-UO-LineName)

# UO.LineName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.LineName();
```

Повертає ім'я автора вибраного запису журналу.

## Параметри

Параметрів немає.

## Повернене значення

string — ім'я автора вибраного запису, наприклад, System або ім'я персонажа; пустий рядок без вибору/без імені. Ім'я не гарантує унікальність персонажа.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Getter не запускає пошук і не вибирає найновіший рядок. Нульові/порожні значення можуть бути діючими даними; враховуйте результат пошуку.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Читати поле після пошуку – прямий скрипт

**Параметри та порядок виконання:**

- notice - приклад шуканого тексту. Getter викликається без параметрів лише після успішного пошуку.
- string — ім'я автора вибраного запису, наприклад, System або ім'я персонажа; пустий рядок без вибору/без імені. Ім'я не гарантує унікальність персонажа.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Прочитати поле конкретного рядка - функція сценарію

**Параметри та порядок виконання:**

- Journal(0) вибирає новий запис. index та value читаються до Print.
- Перевірка index дозволяє відрізнити відсутність запису від допустимого нульового чи порожнього поля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти поле перед наступним пошуком – клас сценарію

**Параметри та порядок виконання:**

- Перший пошук вибирає success, другий замінює чи скидає вибір. saved вже містить копію потрібного поля.
- Збережена var не змінюється під час нового пошуку, очищення або надходження повідомлень.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
