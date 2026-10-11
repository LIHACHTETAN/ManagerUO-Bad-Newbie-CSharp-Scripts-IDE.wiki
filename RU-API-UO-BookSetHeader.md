[Українська](API-UO-BookSetHeader) · [Русский](RU-API-UO-BookSetHeader) · [English](EN-API-UO-BookSetHeader) · [Deutsch](DE-API-UO-BookSetHeader) · [Français](FR-API-UO-BookSetHeader) · [Italiano](IT-API-UO-BookSetHeader) · [Español](ES-API-UO-BookSetHeader) · [繁體中文](ZH-TW-API-UO-BookSetHeader) · [日本語](JA-API-UO-BookSetHeader) · [한국어](KO-API-UO-BookSetHeader)

# UO.BookSetHeader

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.BookSetHeader(object? arg0, object? arg1);
```

Задаёт заголовок и автора открытой редактируемой книги.

## Параметры

- `Title` — Заголовок; графический редактор и команда сохраняют первые 47 символов.
- `Author` — Автор; сохраняются первые 29 символов.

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
UO.BookSetHeader("Mining route", "Alice");
```

### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
