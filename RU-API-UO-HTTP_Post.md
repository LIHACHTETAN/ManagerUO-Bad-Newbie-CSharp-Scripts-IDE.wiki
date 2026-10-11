[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Отправляет текст своему HTTP-сервису методом POST и возвращает текст ответа. Например, скрипт может передать отчёт об остановке маршрута. Это не готовая команда Telegram/Discord: их протокол, авторизация и формат запроса требуют отдельной поддержки.

## Параметры

- `URL` — Обязательная string: полный адрес http:// или https://. Замените example.com адресом своего сервиса. Игра и игровой сервер для этого запроса не нужны; используется обычное сетевое подключение процесса, а не игровой прокси профиля.
- `PostData` — Обязательная string с телом запроса. Отправляется UTF-8 с Content-Type: text/plain; charset=utf-8. Нет автоматического кодирования формы и переключения на application/json. System.Text.Json.JsonSerializer.Serialize лишь формирует текст: сервер примера должен принимать JSON именно как text/plain. Настроить произвольные заголовки этими командами нельзя.

## Возвращает

string — текст ответа; он же доступен через HTTP_Body(). Это не bool и не код HTTP. Пустая строка не доказывает ошибку, а непустая — успех операции на сервере.

## Поведение

- Последний ответ хранится только в текущем runtime скрипта. Следующий GET/POST этого runtime заменяет его; другие одновременно работающие скрипты его не меняют. Ответ не сохраняется в профиль. Если он нужен после следующего запроса, заранее скопируйте тело и заголовки в переменные.
- GET/POST ждут ответа в потоке выполняющегося скрипта. Общий срок запроса и чтения тела — 20 секунд. Остановка скрипта отменяет ожидание; HTTP_Body/HTTP_Header ничего не ждут. Всё тело загружается в память даже при передаче FileStream; это не потоковая загрузка больших файлов.
- Текст декодируется по charset ответа, при отсутствии/неизвестной кодировке — UTF-8. Ответы HTTP 4xx/5xx тоже читаются. При сетевой ошибке или таймауте клиент пишет ошибку, тело и заголовки становятся пустыми; Try/Catch не заменяет проверку ожидаемого ответа. Отмена скрипта распространяется дальше. Ошибка локальной записи файла или неправильного аргумента может быть перехвачена Try/Catch.
- POST обновляет тело и заголовки и возвращает то же тело строкой. Не повторяйте POST автоматически только из-за пустого ответа: сервер мог уже выполнить действие. Проверка accepted/status в примерах — договорённость с вашим сервисом, не встроенный признак HTTP-успеха.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить договорённый ответ сервиса — прямой скрипт

**Параметры и ход выполнения:**

- Сервис принимает текст Route stopped и по договорённости отвечает accepted. Main возвращает true только при таком тексте; это проверка протокола вашего сервиса, не проверка HTTP-кода.
- Адреса example.com иллюстративные и не предоставляют такой сервис. Замените их своими; запуск примера делает реальный HTTP-запрос. Игровых действий пример не выполняет.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Отправить сериализованный JSON и разобрать JSON-ответ — функция сценария

**Параметры и ход выполнения:**

- System.Text.Json.JsonSerializer экранирует строки словаря. Значение status читается после проверки JSON; демонстрационный адрес замените своим.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3. Сохранить ответ до следующего запроса — класс сценария

**Параметры и ход выполнения:**

- firstReply и firstHeaders сохраняют ответ POST. Последующий GET заменяет внутренние буферы, но локальные переменные по-прежнему содержат первый ответ.
- Адреса example.com иллюстративные и не предоставляют такой сервис. Замените их своими; запуск примера делает реальный HTTP-запрос. Игровых действий пример не выполняет.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
