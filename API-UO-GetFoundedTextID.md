[Українська](API-UO-GetFoundedTextID) · [Русский](RU-API-UO-GetFoundedTextID) · [English](EN-API-UO-GetFoundedTextID) · [Deutsch](DE-API-UO-GetFoundedTextID) · [Français](FR-API-UO-GetFoundedTextID) · [Italiano](IT-API-UO-GetFoundedTextID) · [Español](ES-API-UO-GetFoundedTextID) · [繁體中文](ZH-TW-API-UO-GetFoundedTextID) · [日本語](JA-API-UO-GetFoundedTextID) · [한국어](KO-API-UO-GetFoundedTextID)

# UO.GetFoundedTextID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetFoundedTextID();
```

Повертає номер альтернативи пошукового шаблону.

## Параметри

Параметрів немає.

## Повернене значення

int — індекс від 0 у списку непустих альтернатив через |: success|failed дає 0 для success та 1 для failed. За кількох відповідних альтернатив береться перша в шаблоні. Без збігу або після прямого Journal також 0. Це не serial автора, не номер рядка і не type повідомлення.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Спочатку перевіряйте результат пошуку > 0. Значення 0 саме собою не підтверджує успіх. Прогалини по краях та порожні альтернативи видаляються до нумерації.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . У цій адаптації ID означає альтернативу, поля автора та типу доступні окремо через LineID/LineMsgType.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Два результати – прямий скрипт

**Параметри та порядок виконання:**

- success - альтернатива 0, failed - альтернатива 1. Успіх пошуку перевіряється окремо.
- Це аналіз тексту, а чи не підтвердження ігрової операції сервером.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Три результати без регістру - функція сценарію

**Параметри та порядок виконання:**

- -1 відключає регістр. Результати «0», «1», «2» відповідають порядку альтернатив.
- Якщо рядок містить кілька варіантів, повертається перший відповідний шаблон.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти вихід перед читанням іншого рядка – клас сценарію

**Параметри та порядок виконання:**

- Journal(0) змінює вибір і скидає ID альтернативи, тому outcome зберігається заздалегідь.
- Новий виклик getter після Journal не описує попередній шаблон.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
