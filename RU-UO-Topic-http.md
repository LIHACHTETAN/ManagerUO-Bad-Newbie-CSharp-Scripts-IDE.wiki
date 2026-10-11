[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

HTTP-запросы и чтение ответа. Код состояния, заголовок и тело ответа — отдельные данные.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](RU-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](RU-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](RU-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](RU-API-UO-HTTP_Body) |
| Внешние сообщения | [UO.Messenger](RU-API-UO-Messenger) — Telegram, Discord и Viber |

<a id="все-команды-темы"></a>
## Все команды темы

### HTTP Запросы

[UO.HTTP_Get](RU-API-UO-HTTP_Get) · [UO.HTTP_Post](RU-API-UO-HTTP_Post) · [UO.HTTP_Header](RU-API-UO-HTTP_Header) · [UO.HTTP_Body](RU-API-UO-HTTP_Body)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.HTTP_Get

[Параметры, результат и все сценарии](RU-API-UO-HTTP_Get)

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

### UO.HTTP_Body

[Параметры, результат и все сценарии](RU-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
