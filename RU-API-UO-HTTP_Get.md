[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Загружает данные по HTTP/HTTPS. Подходит для чтения настроек со своего сервиса или получения файла; не управляет игровым подключением и не запускает загруженный код.

## Параметры

- `URL` — Обязательная string: полный адрес http:// или https://. Замените example.com адресом своего сервиса. Игра и игровой сервер для этого запроса не нужны; используется обычное сетевое подключение процесса, а не игровой прокси профиля.
- `LStream` — необязательный стандартный .NET System.IO.Stream, доступный для записи: например new System.IO.MemoryStream() или System.IO.File.Create(path). Без него либо с 0/null текст читается HTTP_Body(). Поток получает исходные байты. Для seekable-потока прежнее содержимое обнуляется, а позиция до и после записи становится 0; non-seekable-поток получает запись в текущую позицию. Создание FileStream через File.Create обнуляет файл сразу; родительский каталог должен существовать. Неподходящий аргумент или поток только для чтения отклоняется до запроса.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя использовать как bool, ID или количество байтов. Текст после обычного запроса читается HTTP_Body(), двоичные данные — из переданного потока.

## Поведение

- Последний ответ хранится только в текущем runtime скрипта. Следующий GET/POST этого runtime заменяет его; другие одновременно работающие скрипты его не меняют. Ответ не сохраняется в профиль. Если он нужен после следующего запроса, заранее скопируйте тело и заголовки в переменные.
- GET/POST ждут ответа в потоке выполняющегося скрипта. Общий срок запроса и чтения тела — 20 секунд. Остановка скрипта отменяет ожидание; HTTP_Body/HTTP_Header ничего не ждут. Всё тело загружается в память даже при передаче FileStream; это не потоковая загрузка больших файлов.
- Текст декодируется по charset ответа, при отсутствии/неизвестной кодировке — UTF-8. Ответы HTTP 4xx/5xx тоже читаются. При сетевой ошибке или таймауте клиент пишет ошибку, тело и заголовки становятся пустыми; Try/Catch не заменяет проверку ожидаемого ответа. Отмена скрипта распространяется дальше. Ошибка локальной записи файла или неправильного аргумента может быть перехвачена Try/Catch.
- GET без потока обновляет текст и заголовки. GET с потоком записывает байты, очищает HTTP_Body и сохраняет заголовки. Даже пустой ответ/сетевая ошибка заменяют содержимое потока пустыми данными: для сохранения прежнего файла сначала скачайте в MemoryStream и проверьте данные.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать JSON-конфигурацию с проверкой диапазона — прямой скрипт

**Параметры и ход выполнения:**

- example.com — демонстрационный адрес; замените его своим. System.Text.Json читает тело ответа и принимает только целое minMana от 0 до 100. Пустой/неправильный JSON даёт значение по умолчанию 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. Проверить бинарные байты перед сохранением файла — функция сценария

**Параметры и ход выполнения:**

- Передаётся стандартный System.IO.MemoryStream. Он получает оригинальные байты ответа; HTTP_Body становится пустым. Существующий download.bin заменяется только после получения непустых данных. Проверка длины не доказывает правильность содержимого.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. Скачать бинарный ответ прямо в FileStream — класс сценария

**Параметры и ход выполнения:**

- System.IO.File.Create создаёт или сразу обнуляет файл; GET записывает исходные байты. При пустом ответе файл останется пустым. Для сохранения предыдущей версии сначала используйте MemoryStream, как в предыдущем сценарии. using закрывает поток.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
