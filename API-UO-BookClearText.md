[Українська](API-UO-BookClearText) · [Русский](RU-API-UO-BookClearText) · [English](EN-API-UO-BookClearText) · [Deutsch](DE-API-UO-BookClearText) · [Français](FR-API-UO-BookClearText) · [Italiano](IT-API-UO-BookClearText) · [Español](ES-API-UO-BookClearText) · [繁體中文](ZH-TW-API-UO-BookClearText) · [日本語](JA-API-UO-BookClearText) · [한국어](KO-API-UO-BookClearText)

# UO.BookClearText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.BookClearText();
```

Видаляє текст усіх сторінок відкритої книги, що редагується, зберігаючи заголовок і автора.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Це запит запису, а не true/false і не підтвердження сервера. Сервер може заборонити редагування.

## Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.
- BookClearText надсилає порожній текст для кожної сторінки. Це знищує колишній текст книги; використовуйте на своїй редагованій копії. Заголовок та автор залишаються колишніми.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
UO.BookClearText();
```

### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```
