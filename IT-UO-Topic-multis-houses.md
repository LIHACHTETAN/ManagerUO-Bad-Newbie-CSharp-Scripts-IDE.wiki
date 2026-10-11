[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multi e case

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Oggetti compositi del mondo: case e altri multi, loro parti e posizione sulla mappa.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| GetMultis | [UO.GetMultis](IT-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](IT-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](IT-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](IT-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Multi / Case

[UO.GetMultis](IT-API-UO-GetMultis) · [UO.GetMultiAllParts](IT-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](IT-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](IT-API-UO-IsHouse)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetMultis

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetMultiAllParts)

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
