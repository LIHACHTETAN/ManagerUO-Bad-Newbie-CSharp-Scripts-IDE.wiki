[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

Читает текст одной страницы последней открытой книги.

## Параметры

- `Page` — Номер страницы от 1, не serial книги. Верхняя граница — число страниц, сообщённое сервером.

## Возвращает

string — строки страницы через символ перевода строки, без пустых строк в конце. Пустая строка также возвращается, если книга не открыта, страница ещё не получена или номер неверен. Это не признак, что страница существует или доступна для записи.

## Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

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

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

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
