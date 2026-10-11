[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multis & Maisons

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Objets composites du monde : maisons et autres multi, leurs parties et position sur la carte.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| GetMultis | [UO.GetMultis](FR-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](FR-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](FR-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](FR-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Multis / Maisons

[UO.GetMultis](FR-API-UO-GetMultis) · [UO.GetMultiAllParts](FR-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](FR-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](FR-API-UO-IsHouse)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetMultis

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetMultiAllParts)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
