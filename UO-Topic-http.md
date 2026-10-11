[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

HTTP-запити та читання відповіді. Код стану, заголовок та тіло відповіді – окремі дані.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](API-UO-HTTP_Body) |
| Зовнішні повідомлення | [UO.Messenger](API-UO-Messenger) - Telegram, Discord та Viber |

<a id="все-команды-темы"></a>
## Усі команди теми

### HTTP Запити

[UO.HTTP_Get](API-UO-HTTP_Get) · [UO.HTTP_Post](API-UO-HTTP_Post) · [UO.HTTP_Header](API-UO-HTTP_Header) · [UO.HTTP_Body](API-UO-HTTP_Body)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.HTTP_Get

[Параметри, результат та всі сценарії](API-UO-HTTP_Get)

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

[Параметри, результат та всі сценарії](API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
