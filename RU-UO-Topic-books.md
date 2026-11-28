[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Книги

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Чтение и изменение игровых книг: заголовок, страницы и текст. Допустимые номера страниц и эффект записи смотрите в карточке.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Read Page | [UO.BookGetPageText](RU-UO-Topic-books#uo-bookgetpagetext) |
| Set Page | [UO.BookSetPageText](RU-UO-Topic-books#uo-booksetpagetext) |
| Set Header | [UO.BookSetHeader](RU-UO-Topic-books#uo-booksetheader) |
| Set Text | [UO.BookSetText](RU-UO-Topic-books#uo-booksettext) |
| Clear Text | [UO.BookClearText](RU-UO-Topic-books#uo-bookcleartext) |

<a id="все-команды-темы"></a>
## Все команды темы

### Страницы книги

[UO.BookGetPageText](RU-UO-Topic-books#uo-bookgetpagetext) · [UO.BookSetPageText](RU-UO-Topic-books#uo-booksetpagetext) · [UO.BookSetHeader](RU-UO-Topic-books#uo-booksetheader) · [UO.BookSetText](RU-UO-Topic-books#uo-booksettext) · [UO.BookClearText](RU-UO-Topic-books#uo-bookcleartext)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.BookGetPageText

[Параметры, результат и все сценарии](RU-UO-Topic-books#uo-bookgetpagetext)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Параметры, результат и все сценарии](RU-UO-Topic-books#uo-booksetpagetext)

```csharp
UO.BookSetPageText(2, "Camp A");
```

## Полное описание команд

---

<a name="uo-bookcleartext"></a>
## UO.BookClearText

[Українська](UO-Topic-books#uo-bookcleartext) · [Русский](RU-UO-Topic-books#uo-bookcleartext) · [English](EN-UO-Topic-books#uo-bookcleartext) · [Deutsch](DE-UO-Topic-books#uo-bookcleartext) · [Français](FR-UO-Topic-books#uo-bookcleartext) · [Italiano](IT-UO-Topic-books#uo-bookcleartext) · [Español](ES-UO-Topic-books#uo-bookcleartext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookcleartext) · [日本語](JA-UO-Topic-books#uo-bookcleartext) · [한국어](KO-UO-Topic-books#uo-bookcleartext)

<a name="uo-bookcleartext-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.BookClearText();
```

Удаляет текст всех страниц открытой редактируемой книги, сохраняя заголовок и автора.

<a name="uo-bookcleartext-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-bookcleartext-возвращает"></a>
### Возвращает

void — значения нет. Это запрос записи, а не true/false и не подтверждение сервера. Сервер может запретить редактирование.

<a name="uo-bookcleartext-поведение"></a>
### Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.
- BookClearText отправляет пустой текст для каждой страницы. Это уничтожает прежний текст книги; используйте на своей редактируемой копии. Заголовок и автор остаются прежними.

<a name="uo-bookcleartext-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-bookcleartext-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="uo-bookcleartext-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
UO.BookClearText();
```

<a name="uo-bookcleartext-2-практический-сценарий--функция-сценария"></a>
#### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="uo-bookcleartext-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookcleartext-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](RU-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bookgetpagetext"></a>
## UO.BookGetPageText

[Українська](UO-Topic-books#uo-bookgetpagetext) · [Русский](RU-UO-Topic-books#uo-bookgetpagetext) · [English](EN-UO-Topic-books#uo-bookgetpagetext) · [Deutsch](DE-UO-Topic-books#uo-bookgetpagetext) · [Français](FR-UO-Topic-books#uo-bookgetpagetext) · [Italiano](IT-UO-Topic-books#uo-bookgetpagetext) · [Español](ES-UO-Topic-books#uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-bookgetpagetext) · [日本語](JA-UO-Topic-books#uo-bookgetpagetext) · [한국어](KO-UO-Topic-books#uo-bookgetpagetext)

<a name="uo-bookgetpagetext-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.BookGetPageText(object? page);
```

Читает текст одной страницы последней открытой книги.

<a name="uo-bookgetpagetext-параметры"></a>
### Параметры

- `page` — Номер страницы от 1, не serial книги. Верхняя граница — число страниц, сообщённое сервером.

<a name="uo-bookgetpagetext-возвращает"></a>
### Возвращает

string — строки страницы через символ перевода строки, без пустых строк в конце. Пустая строка также возвращается, если книга не открыта, страница ещё не получена или номер неверен. Это не признак, что страница существует или доступна для записи.

<a name="uo-bookgetpagetext-поведение"></a>
### Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.

<a name="uo-bookgetpagetext-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-bookgetpagetext-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-bookgetpagetext-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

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

<a name="uo-bookgetpagetext-2-практический-сценарий--функция-сценария"></a>
#### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-bookgetpagetext-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bookgetpagetext-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Параметры:** `page` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](RU-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetheader"></a>
## UO.BookSetHeader

[Українська](UO-Topic-books#uo-booksetheader) · [Русский](RU-UO-Topic-books#uo-booksetheader) · [English](EN-UO-Topic-books#uo-booksetheader) · [Deutsch](DE-UO-Topic-books#uo-booksetheader) · [Français](FR-UO-Topic-books#uo-booksetheader) · [Italiano](IT-UO-Topic-books#uo-booksetheader) · [Español](ES-UO-Topic-books#uo-booksetheader) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetheader) · [日本語](JA-UO-Topic-books#uo-booksetheader) · [한국어](KO-UO-Topic-books#uo-booksetheader)

<a name="uo-booksetheader-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Задаёт заголовок и автора открытой редактируемой книги.

<a name="uo-booksetheader-параметры"></a>
### Параметры

- `title` — Заголовок; графический редактор и команда сохраняют первые 47 символов.
- `author` — Автор; сохраняются первые 29 символов.

<a name="uo-booksetheader-возвращает"></a>
### Возвращает

void — значения нет. Это запрос записи, а не true/false и не подтверждение сервера. Сервер может запретить редактирование.

<a name="uo-booksetheader-поведение"></a>
### Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.

<a name="uo-booksetheader-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-booksetheader-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="uo-booksetheader-2-практический-сценарий--функция-сценария"></a>
#### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="uo-booksetheader-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.
- Вспомогательная функция приведена целиком. Её true означает только выполнение локальной проверки и вызова; подтверждение записи сервером она не возвращает.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetheader-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Параметры:** `title` (Any), `author` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](RU-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksetpagetext"></a>
## UO.BookSetPageText

[Українська](UO-Topic-books#uo-booksetpagetext) · [Русский](RU-UO-Topic-books#uo-booksetpagetext) · [English](EN-UO-Topic-books#uo-booksetpagetext) · [Deutsch](DE-UO-Topic-books#uo-booksetpagetext) · [Français](FR-UO-Topic-books#uo-booksetpagetext) · [Italiano](IT-UO-Topic-books#uo-booksetpagetext) · [Español](ES-UO-Topic-books#uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksetpagetext) · [日本語](JA-UO-Topic-books#uo-booksetpagetext) · [한국어](KO-UO-Topic-books#uo-booksetpagetext)

<a name="uo-booksetpagetext-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Заменяет текст одной страницы открытой редактируемой книги.

<a name="uo-booksetpagetext-параметры"></a>
### Параметры

- `page` — Номер страницы от 1, не serial книги. Верхняя граница — число страниц, сообщённое сервером.
- `text` — Текст. Строки разделяются Chr(10); Chr(13) удаляется. До 10 строк на страницу и 53 символов в строке. Нулевой символ запрещён.

<a name="uo-booksetpagetext-возвращает"></a>
### Возвращает

void — значения нет. Это запрос записи, а не true/false и не подтверждение сервера. Сервер может запретить редактирование.

<a name="uo-booksetpagetext-поведение"></a>
### Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.

<a name="uo-booksetpagetext-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-booksetpagetext-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="uo-booksetpagetext-2-практический-сценарий--функция-сценария"></a>
#### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksetpagetext-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.
- Вспомогательная функция приведена целиком. Её true означает только выполнение локальной проверки и вызова; подтверждение записи сервером она не возвращает.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksetpagetext-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Параметры:** `page` (Any), `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](RU-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-booksettext"></a>
## UO.BookSetText

[Українська](UO-Topic-books#uo-booksettext) · [Русский](RU-UO-Topic-books#uo-booksettext) · [English](EN-UO-Topic-books#uo-booksettext) · [Deutsch](DE-UO-Topic-books#uo-booksettext) · [Français](FR-UO-Topic-books#uo-booksettext) · [Italiano](IT-UO-Topic-books#uo-booksettext) · [Español](ES-UO-Topic-books#uo-booksettext) · [繁體中文](ZH-TW-UO-Topic-books#uo-booksettext) · [日本語](JA-UO-Topic-books#uo-booksettext) · [한국어](KO-UO-Topic-books#uo-booksettext)

<a name="uo-booksettext-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.BookSetText(object? text);
```

Записывает текст с первой страницы открытой редактируемой книги.

<a name="uo-booksettext-параметры"></a>
### Параметры

- `text` — Текст. Строки разделяются Chr(10); Chr(13) удаляется. До 10 строк на страницу и 53 символов в строке. Нулевой символ запрещён.

<a name="uo-booksettext-возвращает"></a>
### Возвращает

void — значения нет. Это запрос записи, а не true/false и не подтверждение сервера. Сервер может запретить редактирование.

<a name="uo-booksettext-поведение"></a>
### Поведение

- Сначала откройте нужную книгу игровым действием. Команды используют последнюю открытую книгу: ID книги не принимается. При нескольких книгах убедитесь, что выбрана нужная. Get читает уже загруженные страницы и сам не запрашивает недостающую страницу.
- В менеджере содержимое книги хранится в сеансе и доступно без графики. Закрытие игрового окна сохраняет книгу и черновик, повторное открытие восстанавливает их. Закрытие самой книги удаляет её из открытых книг; разрыв соединения сбрасывает серверные книги.
- Изменения доступны только для редактируемой книги. Неверная страница или слишком длинный текст отклоняются. BookSetText проверяет все страницы до первой отправки: ошибочная поздняя страница не вызывает частичную запись.
- BookSetText: Chr(12) явно разделяет страницы. Если Chr(12) нет, каждые 10 строк образуют страницу. Оставшиеся старые страницы не очищаются: для полной замены сначала отдельно вызовите BookClearText. Пустой текст заменяет только первую страницу.

<a name="uo-booksettext-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-booksettext-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="uo-booksettext-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-2-практический-сценарий--функция-сценария"></a>
#### 2. Практический сценарий — функция сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="uo-booksettext-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Все примеры предполагают, что нужная книга уже открыта, необходимые страницы получены, а для записи книга редактируемая. Числа 1, 2 и 3 — номера страниц; убедитесь, что они существуют. Текст/имена демонстрационные.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-booksettext-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Параметры:** `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](RU-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
