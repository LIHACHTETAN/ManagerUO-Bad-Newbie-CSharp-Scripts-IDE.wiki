[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

HTTP-query e lettura della risposta. Il codice di stato, l'intestazione e il corpo della risposta sono dati separati.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](IT-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](IT-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](IT-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](IT-API-UO-HTTP_Body) |
| Messaggi esterni | [UO.Messenger](IT-API-UO-Messenger) - Telegram, Discord e Viber |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### HTTP Richieste

[UO.HTTP_Get](IT-API-UO-HTTP_Get) · [UO.HTTP_Post](IT-API-UO-HTTP_Post) · [UO.HTTP_Header](IT-API-UO-HTTP_Header) · [UO.HTTP_Body](IT-API-UO-HTTP_Body)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.HTTP_Get

[Parametri, risultato e tutti gli scenari](IT-API-UO-HTTP_Get)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
