[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localizzazione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Recupero del testo cliloc localizzato e informazioni sulla codifica. I nomi dei comandi API non vengono tradotti quando si cambia la lingua.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Cliloc | [UO.GetCliloc](IT-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](IT-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](IT-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Localizzazione

[UO.GetCliloc](IT-API-UO-GetCliloc) · [UO.GetClilocByID](IT-API-UO-GetClilocByID) · [UO.GetUserCodepage](IT-API-UO-GetUserCodepage)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetCliloc

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
