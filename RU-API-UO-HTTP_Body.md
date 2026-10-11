[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.HTTP_Body();
```

Читает текст последнего HTTP-ответа этого скрипта. Например, после HTTP_Get можно разобрать JSON с настройками или сравнить ответ своего сервиса с ожидаемой строкой. Само чтение не обращается в сеть.

## Параметры

Параметров нет.

## Возвращает

string — сохранённый текст. До первого запроса в этом runtime, после GET в поток и после сетевой ошибки — пустая строка. Пустое тело также бывает у нормального ответа, например HTTP 204. Не сравнивайте результат с true/false как признак доставки.

## Поведение

- Последний ответ хранится только в текущем runtime скрипта. Следующий GET/POST этого runtime заменяет его; другие одновременно работающие скрипты его не меняют. Ответ не сохраняется в профиль. Если он нужен после следующего запроса, заранее скопируйте тело и заголовки в переменные.
- GET/POST ждут ответа в потоке выполняющегося скрипта. Общий срок запроса и чтения тела — 20 секунд. Остановка скрипта отменяет ожидание; HTTP_Body/HTTP_Header ничего не ждут. Всё тело загружается в память даже при передаче FileStream; это не потоковая загрузка больших файлов.
- Текст декодируется по charset ответа, при отсутствии/неизвестной кодировке — UTF-8. Ответы HTTP 4xx/5xx тоже читаются. При сетевой ошибке или таймауте клиент пишет ошибку, тело и заголовки становятся пустыми; Try/Catch не заменяет проверку ожидаемого ответа. Отмена скрипта распространяется дальше. Ошибка локальной записи файла или неправильного аргумента может быть перехвачена Try/Catch.
- HTTP_Body только читает последний буфер: не повторяет запрос, не очищает ответ и не выдаёт данные другого скрипта. После двоичного GET используйте MemoryStream.ToArray() либо сохранённый файл, а не этот текстовый буфер.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Разрешить действие только при ожидаемом тексте — прямой скрипт

**Параметры и ход выполнения:**

- Сервис должен вернуть allow. Другой ответ, включая пустой, даёт false. Пример лишь вычисляет разрешение; не запускает движение или бой.
- Адреса example.com иллюстративные и не предоставляют такой сервис. Замените их своими; запуск примера делает реальный HTTP-запрос. Игровых действий пример не выполняет.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Собрать описание из двух ответов — функция сценария

**Параметры и ход выполнения:**

- Сначала сохраняется название маршрута, затем запрашивается описание. Без routeName второй GET заменил бы первый ответ.
- Адреса example.com иллюстративные и не предоставляют такой сервис. Замените их своими; запуск примера делает реальный HTTP-запрос. Игровых действий пример не выполняет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3. Отделить бинарный поток от текстового буфера — класс сценария

**Параметры и ход выполнения:**

- После GET с System.IO.MemoryStream байты находятся в потоке, а HTTP_Body пуст. Это правило действует и для корректного бинарного ответа; пустой текст не означает отсутствие байтов.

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
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
