[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

HTTP-queries and reading the response. The status code, header, and response body are separate data.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](EN-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](EN-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](EN-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](EN-API-UO-HTTP_Body) |
| External messages | [UO.Messenger](EN-API-UO-Messenger) - Telegram, Discord and Viber |

<a id="все-команды-темы"></a>
## All theme commands

### HTTP Requests

[UO.HTTP_Get](EN-API-UO-HTTP_Get) · [UO.HTTP_Post](EN-API-UO-HTTP_Post) · [UO.HTTP_Header](EN-API-UO-HTTP_Header) · [UO.HTTP_Body](EN-API-UO-HTTP_Body)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.HTTP_Get

[Parameters, result and all scenarios](EN-API-UO-HTTP_Get)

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

[Parameters, result and all scenarios](EN-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
