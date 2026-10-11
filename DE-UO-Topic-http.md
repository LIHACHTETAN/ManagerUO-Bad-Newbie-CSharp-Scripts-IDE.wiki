[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

HTTP-Abfragen und Lesen der Antwort. Der Statuscode, der Header und der Antworttext sind separate Daten.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](DE-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](DE-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](DE-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](DE-API-UO-HTTP_Body) |
| Externe Nachrichten | [UO.Messenger](DE-API-UO-Messenger) – Telegram, Discord und Viber |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### HTTP Anfragen

[UO.HTTP_Get](DE-API-UO-HTTP_Get) · [UO.HTTP_Post](DE-API-UO-HTTP_Post) · [UO.HTTP_Header](DE-API-UO-HTTP_Header) · [UO.HTTP_Body](DE-API-UO-HTTP_Body)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.HTTP_Get

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-HTTP_Get)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
