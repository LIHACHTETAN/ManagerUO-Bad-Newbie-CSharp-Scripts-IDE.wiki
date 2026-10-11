[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Lokalisierung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Abrufen lokalisierter Cliloc-Text- und Codierungsinformationen. Die Befehlsnamen API werden beim Wechsel der Sprache nicht übersetzt.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Cliloc | [UO.GetCliloc](DE-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](DE-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](DE-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Lokalisierung

[UO.GetCliloc](DE-API-UO-GetCliloc) · [UO.GetClilocByID](DE-API-UO-GetClilocByID) · [UO.GetUserCodepage](DE-API-UO-GetUserCodepage)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetCliloc

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
