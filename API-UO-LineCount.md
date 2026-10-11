[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.LineCount();
```

Читає кількість відповідних рядків останнього пошуку.

## Параметри

Параметрів немає.

## Повернене значення

int — кількість записів, що збіглися в останній перевіреній області. 0 за відсутності збігів; при newestOnly=true не більше 1. Це не число рядків всього журналу, не число підрядок в одному повідомленні і не позиція знайденого тексту.

## Поведінка

- Пошук враховує ліміт, час, serial, hue та одноаргументний SetJournalLine. Пряме Journal/GetJournal не перераховує лічильник. Очищення скидає його. Лічильник належить мосту поточного скрипту.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Усі збіги – прямий скрипт

**Параметри та порядок виконання:**

- Пошук без ліміту та регістру. Вважаються рядки, а не кількість або всередині рядка.
- результат — позиція плюс 1; сірники - окрема кількість.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. Збіги серед останніх десяти рядків – функція сценарію

**Параметри та порядок виконання:**

- 10 — максимум рядків, що перевіряються; регістр враховується.
- Кількість може бути від 0 до 10, навіть якщо старіших збігів набагато більше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. Пошук із раннім завершенням — клас сценарію

**Параметри та порядок виконання:**

- serial/color=-1, час=0/0 — фільтри вимкнені. true зупиняє пошук на першому відповідному рядку.
- checkedMatches дорівнює 0 або 1 і не показує загальну кількість збігів у всьому журналі.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
