[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Libri

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Lettura e modifica di libri di gioco: titolo, pagine e testo. Consultare la scheda per i numeri di pagina validi e l'effetto di registrazione.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Read Page | [UO.BookGetPageText](IT-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](IT-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](IT-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](IT-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](IT-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Pagine del libro

[UO.BookGetPageText](IT-API-UO-BookGetPageText) · [UO.BookSetPageText](IT-API-UO-BookSetPageText) · [UO.BookSetHeader](IT-API-UO-BookSetHeader) · [UO.BookSetText](IT-API-UO-BookSetText) · [UO.BookClearText](IT-API-UO-BookClearText)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.BookGetPageText

[Parametri, risultato e tutti gli scenari](IT-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Parametri, risultato e tutti gli scenari](IT-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
