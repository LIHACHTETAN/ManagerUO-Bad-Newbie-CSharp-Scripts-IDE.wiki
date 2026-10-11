[Українська](API-UO-BookSetPageText) · [Русский](RU-API-UO-BookSetPageText) · [English](EN-API-UO-BookSetPageText) · [Deutsch](DE-API-UO-BookSetPageText) · [Français](FR-API-UO-BookSetPageText) · [Italiano](IT-API-UO-BookSetPageText) · [Español](ES-API-UO-BookSetPageText) · [繁體中文](ZH-TW-API-UO-BookSetPageText) · [日本語](JA-API-UO-BookSetPageText) · [한국어](KO-API-UO-BookSetPageText)

# UO.BookSetPageText

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.BookSetPageText(object? arg0, object? arg1);
```

Заменяет текст одной страницы открытой редактируемой книги.

## Параметры

- `Page` — Номер страницы от 1, не serial книги. Верхняя граница — число страниц, сообщённое сервером.
- `Text` — Текст. Строки разделяются Chr(10); Chr(13) удаляется. До 10 строк на страницу и 53 символов в строке. Нулевой символ запрещён.

## Возвращает

void — значения нет. Это запрос записи, а не true/false и не подтверждение сервера. Сервер может запретить редактирование.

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
UO.BookSetPageText(2, "Camp A");
```

### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.
- Вспомогательная функция приведена целиком. Её true означает только выполнение локальной проверки и вызова; подтверждение записи сервером она не возвращает.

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
