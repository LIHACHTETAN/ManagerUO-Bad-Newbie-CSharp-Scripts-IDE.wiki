[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Bücher

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Spielbücher lesen und bearbeiten: Titel, Seiten und Text. Die gültigen Seitenzahlen und den Aufnahmeeffekt finden Sie auf der Karte.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Read Page | [UO.BookGetPageText](DE-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](DE-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](DE-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](DE-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](DE-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Buchseiten

[UO.BookGetPageText](DE-API-UO-BookGetPageText) · [UO.BookSetPageText](DE-API-UO-BookSetPageText) · [UO.BookSetHeader](DE-API-UO-BookSetHeader) · [UO.BookSetText](DE-API-UO-BookSetText) · [UO.BookClearText](DE-API-UO-BookClearText)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.BookGetPageText

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
