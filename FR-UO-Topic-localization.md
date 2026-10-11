[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localisation

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Récupération du texte cliloc localisé et des informations de codage. Les noms de commandes API ne sont pas traduits lors du changement de langue.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Cliloc | [UO.GetCliloc](FR-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](FR-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](FR-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Localisation

[UO.GetCliloc](FR-API-UO-GetCliloc) · [UO.GetClilocByID](FR-API-UO-GetClilocByID) · [UO.GetUserCodepage](FR-API-UO-GetUserCodepage)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetCliloc

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
