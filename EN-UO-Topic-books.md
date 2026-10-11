[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Books

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Reading and editing game books: title, pages and text. See the card for valid page numbers and recording effect.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Read Page | [UO.BookGetPageText](EN-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](EN-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](EN-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](EN-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](EN-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## All theme commands

### Book Pages

[UO.BookGetPageText](EN-API-UO-BookGetPageText) · [UO.BookSetPageText](EN-API-UO-BookSetPageText) · [UO.BookSetHeader](EN-API-UO-BookSetHeader) · [UO.BookSetText](EN-API-UO-BookSetText) · [UO.BookClearText](EN-API-UO-BookClearText)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.BookGetPageText

[Parameters, result and all scenarios](EN-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Parameters, result and all scenarios](EN-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
