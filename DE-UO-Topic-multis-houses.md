[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multis & Häuser

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Zusammengesetzte Objekte der Welt: Häuser und andere Multis, ihre Teile und Position auf der Karte.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetMultis | [UO.GetMultis](DE-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](DE-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](DE-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](DE-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Multis / Häuser

[UO.GetMultis](DE-API-UO-GetMultis) · [UO.GetMultiAllParts](DE-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](DE-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](DE-API-UO-IsHouse)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetMultis

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetMultiAllParts)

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
