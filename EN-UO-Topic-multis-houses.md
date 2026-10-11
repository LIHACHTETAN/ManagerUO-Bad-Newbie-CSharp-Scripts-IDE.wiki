[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multis & Houses

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Composite objects of the world: houses and other multi, their parts and position on the map.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| GetMultis | [UO.GetMultis](EN-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](EN-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](EN-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](EN-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## All theme commands

### Multis / Houses

[UO.GetMultis](EN-API-UO-GetMultis) · [UO.GetMultiAllParts](EN-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](EN-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](EN-API-UO-IsHouse)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetMultis

[Parameters, result and all scenarios](EN-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Parameters, result and all scenarios](EN-API-UO-GetMultiAllParts)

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
