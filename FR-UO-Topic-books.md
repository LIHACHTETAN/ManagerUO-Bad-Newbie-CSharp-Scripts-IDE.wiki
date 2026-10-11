[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Livres

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Lecture et édition de livres de jeux : titre, pages et texte. Consultez la carte pour connaître les numéros de page valides et l'effet d'enregistrement.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Read Page | [UO.BookGetPageText](FR-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](FR-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](FR-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](FR-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](FR-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Pages de livre

[UO.BookGetPageText](FR-API-UO-BookGetPageText) · [UO.BookSetPageText](FR-API-UO-BookSetPageText) · [UO.BookSetHeader](FR-API-UO-BookSetHeader) · [UO.BookSetText](FR-API-UO-BookSetText) · [UO.BookClearText](FR-API-UO-BookClearText)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.BookGetPageText

[Paramètres, résultat et tous les scénarios](FR-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Paramètres, résultat et tous les scénarios](FR-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
