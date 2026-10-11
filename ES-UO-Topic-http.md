[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

HTTP-consultas y lectura de la respuesta. El código de estado, el encabezado y el cuerpo de la respuesta son datos separados.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](ES-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](ES-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](ES-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](ES-API-UO-HTTP_Body) |
| Mensajes externos | [UO.Messenger](ES-API-UO-Messenger) - Telegram, Discord y Viber |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### HTTP Solicitudes

[UO.HTTP_Get](ES-API-UO-HTTP_Get) · [UO.HTTP_Post](ES-API-UO-HTTP_Post) · [UO.HTTP_Header](ES-API-UO-HTTP_Header) · [UO.HTTP_Body](ES-API-UO-HTTP_Body)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.HTTP_Get

[Parámetros, resultado y todos los escenarios](ES-API-UO-HTTP_Get)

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

[Parámetros, resultado y todos los escenarios](ES-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
