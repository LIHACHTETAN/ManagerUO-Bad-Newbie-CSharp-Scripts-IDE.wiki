[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

Читає текст однієї сторінки останньої відкритої книги.

## Параметри

- `Page` — Номер сторінки від 1, не serial книги. Верхня межа – кількість сторінок, повідомлена сервером.

## Повернене значення

string — рядки сторінки через символ перекладу рядка без порожніх рядків наприкінці. Порожній рядок також повертається, якщо книга не відкрита, сторінку ще не отримано або номер неправильний. Це не є ознакою, що сторінка існує або доступна для запису.

## Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
