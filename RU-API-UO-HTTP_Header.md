[Українська](API-UO-HTTP_Header) · [Русский](RU-API-UO-HTTP_Header) · [English](EN-API-UO-HTTP_Header) · [Deutsch](DE-API-UO-HTTP_Header) · [Français](FR-API-UO-HTTP_Header) · [Italiano](IT-API-UO-HTTP_Header) · [Español](ES-API-UO-HTTP_Header) · [繁體中文](ZH-TW-API-UO-HTTP_Header) · [日本語](JA-API-UO-HTTP_Header) · [한국어](KO-API-UO-HTTP_Header)

# UO.HTTP_Header

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.HTTP_Header();
```

Читает заголовки последнего HTTP-ответа этого скрипта: например, Content-Type, чтобы узнать заявленный формат данных. Это не тело ответа, не заголовки запроса и не числовой код HTTP.

## Параметры

Параметров нет.

## Возвращает

string — строки вида Имя: значение, разделённые CRLF. До первого запроса и после сетевой ошибки — пустая строка. Строки HTTP/1.1 200 OK здесь нет; код состояния не представлен отдельной командой. Порядок и регистр имён не гарантированы.

## Поведение

- Последний ответ хранится только в текущем runtime скрипта. Следующий GET/POST этого runtime заменяет его; другие одновременно работающие скрипты его не меняют. Ответ не сохраняется в профиль. Если он нужен после следующего запроса, заранее скопируйте тело и заголовки в переменные.
- GET/POST ждут ответа в потоке выполняющегося скрипта. Общий срок запроса и чтения тела — 20 секунд. Остановка скрипта отменяет ожидание; HTTP_Body/HTTP_Header ничего не ждут. Всё тело загружается в память даже при передаче FileStream; это не потоковая загрузка больших файлов.
- Текст декодируется по charset ответа, при отсутствии/неизвестной кодировке — UTF-8. Ответы HTTP 4xx/5xx тоже читаются. При сетевой ошибке или таймауте клиент пишет ошибку, тело и заголовки становятся пустыми; Try/Catch не заменяет проверку ожидаемого ответа. Отмена скрипта распространяется дальше. Ошибка локальной записи файла или неправильного аргумента может быть перехвачена Try/Catch.
- HTTP_Header объединяет заголовки ответа и его содержимого. После двоичного GET они тоже доступны. Проверять имя следует без учёта регистра. Content-Type — заявление сервера, а не проверка содержимого; не выполняйте загруженный текст как код.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать заголовок ответа без зависимости от регистра — прямой скрипт

**Параметры и ход выполнения:**

- Заголовки разбираются по строкам. Имя Content-Type сравнивается без учёта регистра; при отсутствии строки возвращается пустая строка.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

### 2. Проверить объявленный JSON Content-Type — функция сценария

**Параметры и ход выполнения:**

- Проверяется локально сохранённый текст заголовков. Content-Type сам по себе не гарантирует правильность JSON; содержимое отдельно проверяйте System.Text.Json.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

### 3. Сохранить заголовки бинарного ответа — класс сценария

**Параметры и ход выполнения:**

- GET направляет исходные байты в System.IO.MemoryStream. Заголовки последнего ответа по-прежнему читаются HTTP_Header; текстовый HTTP_Body для этой формы пуст. В файл сохраняются только заголовки.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```
