[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

HTTP-requêtes et lecture de la réponse. Le code d'état, l'en-tête et le corps de la réponse sont des données distinctes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](FR-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](FR-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](FR-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](FR-API-UO-HTTP_Body) |
| Messages externes | [UO.Messenger](FR-API-UO-Messenger) - Télégramme, Discord et Viber |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### HTTP Requêtes

[UO.HTTP_Get](FR-API-UO-HTTP_Get) · [UO.HTTP_Post](FR-API-UO-HTTP_Post) · [UO.HTTP_Header](FR-API-UO-HTTP_Header) · [UO.HTTP_Body](FR-API-UO-HTTP_Body)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.HTTP_Get

[Paramètres, résultat et tous les scénarios](FR-API-UO-HTTP_Get)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
