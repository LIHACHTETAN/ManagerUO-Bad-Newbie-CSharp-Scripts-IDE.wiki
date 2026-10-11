[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Відправляє текст своєму HTTP-сервісу методом POST та повертає текст відповіді. Наприклад, скрипт може передати звіт про зупинку маршруту. Це не готова команда Telegram/Discord: їх протокол, авторизація та формат запиту потребують окремої підтримки.

## Параметри

- `URL` — Обов'язкова string: повна адреса http:// або https://. Замініть example.com на адресу свого сервісу. Гра та ігровий сервер для цього запиту не потрібні; використовується звичайне мережне підключення процесу, а не ігровий проксі профілю.
- `PostData` — Обов'язкова string з тілом запиту. Надсилається UTF-8 з Content-Type: text/plain; charset=utf-8. Немає автоматичного кодування форми та перемикання на application/json. System.Text.Json.JsonSerializer.Serialize лише формує текст: сервер прикладу повинен приймати JSON саме як text/plain. Налаштувати довільні заголовки цими командами не можна.

## Повернене значення

string - текст відповіді; він доступний через HTTP_Body(). Це не bool і не код HTTP. Порожній рядок не доводить помилку, а непустий — успіх операції на сервері.

## Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- POST оновлює тіло та заголовки та повертає те ж тіло рядком. Не повторюйте POST автоматично лише через порожню відповідь: сервер міг уже виконати дію. Перевірка accepted/status у прикладах — домовленість із вашим сервісом, не вбудована ознака HTTP-успіху.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити домовлену відповідь сервісу — прямий скрипт

**Параметри та порядок виконання:**

- Сервіс приймає текст Route stopped та за домовленістю відповідає accepted. Main повертає true тільки за такого тексту; це перевірка протоколу вашого сервісу, не перевірка HTTP-коду.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Надіслати серіалізовану JSON та розібрати JSON-відповідь — функція сценарію

**Параметри та порядок виконання:**

- System.Text.Json.JsonSerializer екранує рядки словника. Значення status читається після перевірки JSON; демонстраційну адресу замініть своєю.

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

### 3. Зберегти відповідь до наступного запиту - клас сценарію

**Параметри та порядок виконання:**

- firstReply та firstHeaders зберігають відповідь POST. Наступний GET замінює внутрішні буфери, але локальні змінні, як і раніше, містять першу відповідь.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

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
