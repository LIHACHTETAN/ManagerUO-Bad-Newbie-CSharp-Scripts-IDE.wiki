[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localization

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Retrieving localized cliloc text and encoding information. The command names API are not translated when changing the language.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Cliloc | [UO.GetCliloc](EN-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](EN-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](EN-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## All theme commands

### Localization

[UO.GetCliloc](EN-API-UO-GetCliloc) · [UO.GetClilocByID](EN-API-UO-GetClilocByID) · [UO.GetUserCodepage](EN-API-UO-GetUserCodepage)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetCliloc

[Parameters, result and all scenarios](EN-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parameters, result and all scenarios](EN-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
